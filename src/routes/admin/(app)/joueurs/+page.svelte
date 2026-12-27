<script lang="ts">
	import { enhance } from '$app/forms';
	import { page } from '$app/state';
	import { goto } from '$app/navigation';
	import Donut from '$lib/components/admin/charts/Donut.svelte';
	import BarChart from '$lib/components/admin/charts/BarChart.svelte';
	import ChartCard from '$lib/components/admin/charts/Card.svelte';
	import { DOSSIER_SECTIONS, MONTH_LABELS, FEES } from '$lib/dossier';

	let { data } = $props();

	const STAGES = [
		{ key: 'complete', group: 'academie', label: "Membres — dossier complet", short: 'Membres', dot: 'bg-green-500', badge: 'bg-green-100 text-green-800', bar: 'border-l-green-500' },
		{ key: 'accepted', group: 'academie', label: 'Acceptés — dossier à compléter', short: 'Dossier à compléter', dot: 'bg-blue-500', badge: 'bg-blue-100 text-blue-800', bar: 'border-l-blue-500' },
		{ key: 'pending', group: 'autres', label: 'À traiter', short: 'À traiter', dot: 'bg-amber-400', badge: 'bg-amber-100 text-amber-800', bar: 'border-l-amber-400' },
		{ key: 'absent', group: 'autres', label: 'Pas venus', short: 'Pas venus', dot: 'bg-gray-400', badge: 'bg-gray-200 text-gray-700', bar: 'border-l-gray-400' },
		{ key: 'archived', group: 'autres', label: 'Archivés', short: 'Archivés', dot: 'bg-gray-300', badge: 'bg-gray-100 text-gray-500', bar: 'border-l-gray-200' },
		{ key: 'left', group: 'autres', label: 'Ne continuent plus', short: 'Anciens', dot: 'bg-slate-400', badge: 'bg-slate-200 text-slate-600', bar: 'border-l-slate-300' },
		{ key: 'rejected', group: 'autres', label: 'Refusés', short: 'Refusés', dot: 'bg-red-400', badge: 'bg-red-100 text-red-700', bar: 'border-l-red-400' }
		,{ key: 'all', group: 'autres', label: 'Tous', short: 'Tous', dot: 'bg-dark', badge: 'bg-dark/10 text-dark', bar: 'border-l-dark/30' }
	];

	let search = $state('');
	let stageFilter = $state('complete');
	let typeFilter = $state('all');
	let view = $state<'cartes' | 'liste' | 'pipeline'>('cartes');
	let tab = $state<'resume' | 'dossier' | 'paiements' | 'presences'>('resume');

	const norm = (s: string) =>
		(s ?? '').normalize('NFD').replace(/[̀-ͯ]/g, '').toLowerCase();

	let filtered = $derived(
		data.players.filter(
			(p: any) =>
				(stageFilter === 'all' || p.stage === stageFilter) &&
				(typeFilter === 'all' || p.type === typeFilter) &&
				norm(`${p.first_name} ${p.last_name} ${p.email}`).includes(norm(search.trim()))
		)
	);

	let pipeItems = $derived(
		data.players.filter(
			(p: any) =>
				(typeFilter === 'all' || p.type === typeFilter) &&
				norm(`${p.first_name} ${p.last_name} ${p.email}`).includes(norm(search.trim()))
		)
	);
	const PAGE_SIZE = 10;
	let showCharts = $state(true);
	const STAGE_COLORS: Record<string, string> = { complete: '#22c55e', accepted: '#3b82f6', pending: '#fbbf24', absent: '#94a3b8', archived: '#64748b', left: '#a8a29e', rejected: '#f87171' };
	let stageSlices = $derived(
		STAGES.filter((s) => s.key !== 'all').map((s) => ({ label: s.short, value: data.players.filter((p: any) => p.stage === s.key).length, color: STAGE_COLORS[s.key] }))
	);
	let genderSlices = $derived.by(() => {
		const base = data.players.filter((p: any) => p.stage === 'complete');
		const f = base.filter((p: any) => isFemale(p.gender)).length;
		return [
			{ label: 'Filles', value: f, color: '#c084fc' },
			{ label: 'Garçons', value: base.length - f, color: '#60a5fa' }
		];
	});
	let ageBars = $derived.by(() => {
		const base = data.players.filter((p: any) => p.stage === 'complete');
		const groups = [['≤10', 0, 10], ['11-12', 11, 12], ['13-14', 13, 14], ['15-16', 15, 16], ['17-18', 17, 18], ['19+', 19, 99]] as const;
		return groups.map(([label, lo, hi]) => ({
			label,
			value: base.filter((p: any) => {
				const a = age(p.birth_date);
				return a !== null && a >= lo && a <= hi;
			}).length
		}));
	});
	let payRate = $derived.by(() => {
		const base = data.players.filter((p: any) => p.stage === 'complete');
		const paid = base.filter((p: any) => monthPaid(p)).length;
		return [
			{ label: 'Payé', value: paid, color: '#22c55e' },
			{ label: 'À payer', value: base.length - paid, color: '#f87171' }
		];
	});
	const thisMonthKey = new Date().toISOString().slice(0, 7);
	const monthPaid = (p: any) => (p.paiements as any[]).some((e) => e.type === 'mensuel' && e.mois === thisMonthKey);
	function presRate(p: any) {
		const v = Object.values(p.presences as Record<string, string>);
		const n = v.length;
		return n ? Math.round((v.filter((x) => x === 'present').length / n) * 100) : null;
	}
	let pageNum = $state(1);
	let pageCount = $derived(Math.max(1, Math.ceil(filtered.length / PAGE_SIZE)));
	let pageItems = $derived(filtered.slice((pageNum - 1) * PAGE_SIZE, pageNum * PAGE_SIZE));
	$effect(() => {
		search; stageFilter; typeFilter;
		pageNum = 1;
	});

	let counts = $derived(
		Object.fromEntries(STAGES.map((s) => [s.key, s.key === 'all' ? data.players.length : data.players.filter((p: any) => p.stage === s.key).length]))
	);

	let selectedId = $derived(page.url.searchParams.get('joueur'));
	let selected = $derived(data.players.find((p: any) => String(p.id) === selectedId) ?? null);

	function open(p: any, t: typeof tab = 'resume') {
		tab = t;
		window.scrollTo({ top: 0 });
		goto(`?joueur=${p.id}`, { noScroll: true, keepFocus: true });
	}
	function close() {
		goto('?', { noScroll: true });
	}

	const isFemale = (g: string) =>
		['fille', 'femme', 'female', 'f', 'girl', 'woman'].includes((g ?? '').toLowerCase());

	function age(d: string) {
		if (!d) return null;
		const b = new Date(d);
		return Math.floor((Date.now() - b.getTime()) / 31557600000);
	}
	function fmtDate(d: string) {
		if (!d) return '—';
		return new Date(d).toLocaleDateString('fr-BE', { day: '2-digit', month: 'short', year: 'numeric' });
	}
	function initials(p: any) {
		return `${p.first_name?.[0] ?? ''}${p.last_name?.[0] ?? ''}`.toUpperCase();
	}
	function stageOf(p: any) {
		return STAGES.find((s) => s.key === p.stage)!;
	}
	function show(v: any) {
		if (v === true) return 'Oui';
		if (v === false) return 'Non';
		if (v === null || v === undefined || v === '') return '—';
		return String(v);
	}
	function fee(p: any) {
		return isFemale(p.gender) ? FEES.monthly.fille : FEES.monthly.garcon;
	}
	function presenceList(p: any) {
		return Object.entries(p.presences as Record<string, string>).sort((a, b) => b[0].localeCompare(a[0]));
	}
	function monthLabel(m: string) {
		if (!m) return '';
		const [y, mo] = m.split('-');
		return `${MONTH_LABELS[Number(mo) - 1]} ${y}`;
	}

	// ---- Évaluation / fiche (stockée dans Registration.stats, modifiable ici) ----
	const TECH = [
		['dribble', 'Dribble', 'bg-green-500'],
		['passe', 'Passe', 'bg-blue-500'],
		['finition', 'Finition', 'bg-blue-500'],
		['controle', 'Contrôle', 'bg-green-500'],
		['vitesse', 'Vitesse', 'bg-green-500'],
		['vision', 'Vision du jeu', 'bg-blue-500']
	] as const;
	const POTENTIALS = ['Élevé', 'Moyen', 'À développer'];

	function initEv(p: any) {
		const st = p?.stats ?? {};
		const e = st.evaluation ?? {};
		return {
			height: st.height ?? '',
			weight: st.weight ?? '',
			goals: st.goals ?? '',
			assists: st.assists ?? '',
			games: st.games ?? '',
			foot: st.foot ?? '',
			global: e.global ?? 0,
			progress: e.progress ?? 0,
			level: e.level ?? '',
			potential: e.potential ?? '',
			technique: Object.fromEntries(TECH.map(([k]) => [k, e.technique?.[k] ?? 0])) as Record<string, number>,
			objectives: (e.objectives ?? []).join('\n')
		};
	}
	let ev = $state(initEv(null));
	let evFor = '';
	$effect(() => {
		const id = selected ? String(selected.id) : '';
		// Recharge le formulaire quand on change de joueur ou que les données sont mises à jour
		const snap = selected ? JSON.stringify(selected.stats ?? {}) : '';
		const key = id + snap;
		if (key !== evFor) {
			evFor = key;
			ev = initEv(selected);
		}
	});
	const bsaNumber = (p: any) => `BSA-${String(p.id).padStart(5, '0')}`;
	const photoOf = (p: any) => (p.dossier?.photo_club ? `/admin/id-card/${p.dossier.photo_club}` : null);
	const objectiveList = $derived(ev.objectives.split('\n').map((l: string) => l.trim()).filter(Boolean));
	const CIRC = 2 * Math.PI * 44;

	// Radar du profil technique (6 axes)
	const radarPoint = (i: number, v: number, R = 44) => {
		const a = (-90 + i * 60) * (Math.PI / 180);
		return [60 + Math.cos(a) * R * (v / 100), 60 + Math.sin(a) * R * (v / 100)];
	};
	let radarPoly = $derived(
		TECH.map(([k], i) => radarPoint(i, Math.min(100, Math.max(0, Number(ev.technique[k]) || 0))).map((n) => n.toFixed(1)).join(',')).join(' ')
	);
	const radarRing = (v: number) => TECH.map((_, i) => radarPoint(i, v).map((n) => n.toFixed(1)).join(',')).join(' ');

	// Présences : taux + 6 derniers mois
	function monthsBack(n: number) {
		const out: string[] = [];
		const d = new Date();
		d.setDate(1);
		for (let i = n - 1; i >= 0; i--) {
			const x = new Date(d.getFullYear(), d.getMonth() - i, 1);
			out.push(`${x.getFullYear()}-${String(x.getMonth() + 1).padStart(2, '0')}`);
		}
		return out;
	}
	const MONTH_SHORT = ['Jan', 'Fév', 'Mar', 'Avr', 'Mai', 'Juin', 'Juil', 'Août', 'Sep', 'Oct', 'Nov', 'Déc'];
	const shortMonth = (k: string) => MONTH_SHORT[Number(k.slice(5, 7)) - 1];
	let presStats = $derived.by(() => {
		const list = Object.entries((selected?.presences ?? {}) as Record<string, string>);
		const present = list.filter(([, v]) => v === 'present').length;
		const months = monthsBack(6).map((k) => {
			const m = list.filter(([d]) => d.startsWith(k));
			const pr = m.filter(([, v]) => v === 'present').length;
			return { k, total: m.length, pct: m.length ? Math.round((pr / m.length) * 100) : null };
		});
		return { total: list.length, present, absent: list.length - present, rate: list.length ? Math.round((present / list.length) * 100) : null, months };
	});
	// Paiements : 12 derniers mois
	let payStats = $derived.by(() => {
		const ent = ((selected?.paiements ?? []) as any[]).filter((e) => e.type === 'mensuel');
		const months = monthsBack(12).map((k) => ({ k, paid: ent.some((e) => e.mois === k) }));
		return { months, paid: months.filter((m) => m.paid).length };
	});
	const maxStat = $derived(Math.max(10, Number(ev.games) || 0, Number(ev.goals) || 0, Number(ev.assists) || 0));
	let evSaved = $state(false);
	let evSaving = $state(false);

	let today = new Date().toISOString().slice(0, 10);
	let thisMonth = today.slice(0, 7);
	let payType = $state('mensuel');
</script>

{#if !selected}
<div class="space-y-3">
	<header class="flex flex-wrap items-end justify-between gap-3">
		<div></div>
		<div class="flex max-w-full overflow-x-auto rounded-full bg-white p-1 shadow-sm">
			{#each [['cartes', 'Cartes'], ['liste', 'Liste'], ['pipeline', 'Pipeline']] as [k, l]}
				<button
					onclick={() => (view = k as any)}
					class="whitespace-nowrap rounded-full px-4 py-1.5 text-sm font-medium {view === k ? 'bg-dark text-white' : 'text-dark-accent'}"
					>{l}</button
				>
			{/each}
		</div>
	</header>

	{#if data.loadError}
		<p class="rounded-xl bg-red-50 p-4 text-sm text-red-700">Impossible de charger les joueurs.</p>
	{/if}

	<!-- Onglets : académie d'abord, le reste ensuite -->
	<select value={stageFilter} onchange={(e) => (stageFilter = e.currentTarget.value)} class="w-full rounded-xl border border-dark-accent/10 bg-white px-4 py-2 text-sm text-dark shadow-sm md:hidden">
		{#each STAGES as s}<option value={s.key}>{s.short} ({counts[s.key]})</option>{/each}
	</select>
	<div class="hidden flex-wrap items-center gap-2 md:flex">
		{#each STAGES as s, i}
			{#if i > 0 && STAGES[i - 1].group !== s.group}
				<span class="mx-1 h-6 w-px bg-dark-accent/20"></span>
			{/if}
			<button
				onclick={() => (stageFilter = s.key)}
				class="flex items-center gap-2 rounded-full px-4 py-2 text-sm font-medium {stageFilter === s.key
					? 'bg-dark text-white'
					: s.group === 'academie'
						? 'bg-white text-dark shadow-sm hover:bg-[#eceef1]'
						: 'bg-transparent text-dark-accent hover:bg-white'}"
			>
				<span class="h-2 w-2 rounded-full {s.dot}"></span>{s.short}
				<span class="opacity-60">{counts[s.key]}</span>
			</button>
		{/each}
	</div>

	<div class="flex flex-wrap gap-3">
		<input
			bind:value={search}
			placeholder="Rechercher un nom ou un email…"
			class="min-w-60 flex-1 rounded-xl border border-dark-accent/10 bg-white px-4 py-2 text-sm"
		/>
		<select bind:value={typeFilter} class="rounded-xl border border-dark-accent/10 bg-white px-4 py-2 text-sm text-dark shadow-sm">
			<option value="all">Tous</option>
			<option value="academie">Faire un essai</option>
			<option value="talent_days">Talent Day</option>
		</select>
	</div>

	<div class="hidden items-center justify-end md:flex">
		<button onclick={() => (showCharts = !showCharts)} class="rounded-full px-3 py-1 text-xs text-dark-accent hover:bg-dark-accent/10">{showCharts ? 'Masquer les graphiques' : 'Afficher les graphiques'}</button>
	</div>
	{#if showCharts}
		<div class="hidden gap-3 md:grid md:grid-cols-2 xl:grid-cols-4">
			<ChartCard title="Étapes"><Donut data={stageSlices} size={92} /></ChartCard>
			<ChartCard title="Membres · filles / garçons"><Donut data={genderSlices} size={92} /></ChartCard>
			<ChartCard title="Membres · âges"><BarChart data={ageBars} height={110} color="#3b82f6" /></ChartCard>
			<ChartCard title="Mois en cours · membres"><Donut data={payRate} size={92} center={`${payRate[0].value + payRate[1].value ? Math.round((payRate[0].value / (payRate[0].value + payRate[1].value)) * 100) : 0}%`} sub="payés" /></ChartCard>
		</div>
	{/if}

	{#if view === 'cartes'}
		<div class="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-5">
			{#each pageItems as p (p.id)}
				{@const rate = presRate(p)}
				<button
					onclick={() => open(p)}
					class="flex flex-col rounded-2xl border-t-4 bg-white p-3.5 text-left shadow-sm transition hover:-translate-y-0.5 hover:shadow-md {stageOf(p).bar.replace('border-l-', 'border-t-')}"
				>
					<div class="flex items-center gap-3">
						{#if photoOf(p)}
							<img src={photoOf(p)} alt="" class="h-10 w-10 shrink-0 rounded-full object-cover ring-2 ring-secondary/60" />
						{:else}
							<span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-dark text-xs font-semibold text-white">{initials(p)}</span>
						{/if}
						<div class="min-w-0 flex-1">
							<p class="font-clash truncate text-sm text-dark">{p.first_name} {p.last_name}</p>
							<p class="truncate text-xs text-dark-accent">
								{[p.preferred_position, age(p.birth_date) ? `${age(p.birth_date)} ans` : null].filter(Boolean).join(' · ') || '—'}
							</p>
						</div>
						{#if p.stats?.evaluation?.global}
							<span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-full border-2 border-green-500 text-xs font-bold text-green-400" title="Note globale">{p.stats.evaluation.global}</span>
						{/if}
					</div>
					<p class="mt-2 truncate text-xs text-dark-accent">{p.current_club ?? '—'}</p>
					<div class="mt-2 flex flex-wrap gap-1">
						<span class="rounded-full bg-[#f4f5f7] px-2.5 py-1 text-[11px] text-dark-accent">{p.type === 'talent_days' ? 'Talent Day' : 'Faire un essai'}</span>
						{#if p.stage === 'accepted'}
							<span class="rounded-full bg-blue-100 px-2.5 py-1 text-[11px] font-medium text-blue-800">Formulaire en attente</span>
						{/if}
						{#if p.venue === true}<span class="rounded-full bg-green-100 px-2.5 py-1 text-[11px] font-medium text-green-700">Venu</span>{/if}
						{#if p.venue === false}<span class="rounded-full bg-red-100 px-2.5 py-1 text-[11px] font-medium text-red-600">Pas venu</span>{/if}
					</div>
					{#if p.stage === 'complete'}
						<div class="mt-2 grid grid-cols-2 gap-2 border-t border-dark-accent/10 pt-2 text-xs">
							<div>
								<p class="text-dark-accent">Mois en cours</p>
								<p class="font-medium {monthPaid(p) ? 'text-green-700' : 'text-amber-600'}">{monthPaid(p) ? '✓ Payé' : 'À payer'}</p>
							</div>
							<div>
								<p class="text-dark-accent">Présence</p>
								<p class="font-medium {rate === null ? 'text-dark-accent' : rate >= 75 ? 'text-green-700' : rate >= 50 ? 'text-amber-600' : 'text-red-600'}">{rate === null ? '—' : `${rate}%`}</p>
							</div>
						</div>
					{/if}
				</button>
			{:else}
				<p class="col-span-full rounded-2xl bg-white p-8 text-center text-sm text-dark-accent shadow-sm">Aucun joueur.</p>
			{/each}
		</div>
		{#if pageCount > 1}
			<div class="flex items-center justify-between text-sm text-dark-accent">
				<span>{(pageNum - 1) * PAGE_SIZE + 1}–{Math.min(pageNum * PAGE_SIZE, filtered.length)} sur {filtered.length}</span>
				<div class="flex gap-1">
					<button disabled={pageNum === 1} onclick={() => pageNum--} class="rounded-lg bg-white px-3 py-1.5 disabled:opacity-40">←</button>
					{#each Array(pageCount) as _, i}
						<button onclick={() => (pageNum = i + 1)} class="rounded-lg px-3 py-1.5 {pageNum === i + 1 ? 'bg-dark text-white' : 'bg-white'}">{i + 1}</button>
					{/each}
					<button disabled={pageNum === pageCount} onclick={() => pageNum++} class="rounded-lg bg-white px-3 py-1.5 disabled:opacity-40">→</button>
				</div>
			</div>
		{/if}
	{:else if view === 'liste'}
		<div class="overflow-x-auto rounded-2xl bg-white shadow-sm">
			<table class="w-full text-left text-sm">
				<thead class="border-b border-dark-accent/10 text-xs uppercase text-dark-accent">
					<tr>
						<th class="px-4 py-3">Joueur</th>
						<th class="px-4 py-3">Étape</th>
						<th class="hidden px-4 py-3 md:table-cell">Origine</th>
						<th class="hidden px-4 py-3 lg:table-cell">Club</th>
						<th class="hidden px-4 py-3 lg:table-cell">Reçu le</th>
					</tr>
				</thead>
				<tbody>
					{#each pageItems as p (p.id)}
						<tr
							onclick={() => open(p)}
							class="cursor-pointer border-b border-dark-accent/5 last:border-0 hover:bg-[#f4f5f7] {selectedId === String(p.id) ? 'bg-[#f4f5f7]' : ''}"
						>
							<td class="border-l-4 px-4 py-2 {stageOf(p).bar}">
								<div class="flex items-center gap-3">
									<span class="flex h-9 w-9 items-center justify-center rounded-full bg-dark text-xs font-semibold text-white">{initials(p)}</span>
									<div>
										<div class="font-medium text-dark">{p.first_name} {p.last_name}</div>
										<div class="text-xs text-dark-accent">{p.email}</div>
									</div>
								</div>
							</td>
							<td class="px-4 py-2">
								<span class="inline-flex items-center gap-2 rounded-full px-3 py-1 text-xs font-medium {stageOf(p).badge}">
									<span class="h-2 w-2 rounded-full {stageOf(p).dot}"></span>{stageOf(p).short}
								</span>
							</td>
							<td class="hidden px-4 py-3 md:table-cell">{p.type === 'talent_days' ? 'Talent Day' : 'Faire un essai'}</td>
							<td class="hidden px-4 py-3 lg:table-cell">{p.current_club ?? '—'}</td>
							<td class="hidden px-4 py-3 lg:table-cell">{fmtDate(p.date_created)}</td>
						</tr>
					{:else}
						<tr><td colspan="5" class="px-4 py-8 text-center text-dark-accent">Aucun joueur.</td></tr>
					{/each}
				</tbody>
			</table>
		</div>
		{#if pageCount > 1}
			<div class="flex items-center justify-between text-sm text-dark-accent">
				<span>{(pageNum - 1) * PAGE_SIZE + 1}–{Math.min(pageNum * PAGE_SIZE, filtered.length)} sur {filtered.length}</span>
				<div class="flex gap-1">
					<button disabled={pageNum === 1} onclick={() => pageNum--} class="rounded-lg bg-white px-3 py-1.5 disabled:opacity-40">←</button>
					{#each Array(pageCount) as _, i}
						<button onclick={() => (pageNum = i + 1)} class="rounded-lg px-3 py-1.5 {pageNum === i + 1 ? 'bg-dark text-white' : 'bg-white'}">{i + 1}</button>
					{/each}
					<button disabled={pageNum === pageCount} onclick={() => pageNum++} class="rounded-lg bg-white px-3 py-1.5 disabled:opacity-40">→</button>
				</div>
			</div>
		{/if}
	{:else}
		<div class="grid gap-4 lg:grid-cols-5">
			{#each STAGES.filter((x) => !['archived', 'left', 'all'].includes(x.key)) as s}
				<section class="rounded-2xl bg-[#eceef1] p-3">
					<h2 class="flex items-center gap-2 px-1 text-sm font-semibold text-dark">
						<span class="h-2 w-2 rounded-full {s.dot}"></span>{s.label}
						<span class="ml-auto text-dark-accent">{pipeItems.filter((p: any) => p.stage === s.key).length}</span>
					</h2>
					<div class="mt-3 space-y-2">
						{#each pipeItems.filter((p: any) => p.stage === s.key).slice(0, 10) as p (p.id)}
							<button onclick={() => open(p)} class="w-full rounded-xl border-l-4 bg-white p-3 text-left shadow-sm hover:shadow {s.bar}">
								<div class="text-sm font-medium text-dark">{p.first_name} {p.last_name}</div>
								<div class="text-xs text-dark-accent">{p.current_club ?? '—'} · {p.preferred_position ?? '—'}</div>
							</button>
						{/each}
						{#if pipeItems.filter((p: any) => p.stage === s.key).length > 10}
							<button onclick={() => { stageFilter = s.key; view = 'liste'; }} class="w-full rounded-xl py-2 text-xs font-medium text-dark-accent hover:bg-white">
								Voir les {pipeItems.filter((p: any) => p.stage === s.key).length} →
							</button>
						{/if}
					</div>
				</section>
			{/each}
		</div>
	{/if}
</div>
{:else}
<!-- Fiche joueur : occupe tout le tableau de bord -->
	{@const p = selected}
	<div class="space-y-4">
		<button onclick={close} class="inline-flex items-center gap-2 rounded-full bg-white px-4 py-2 text-sm font-medium text-dark shadow-sm hover:opacity-90">← Retour aux joueurs</button>
		<section class="bsa-fiche overflow-hidden rounded-3xl">
			<div class="border-b border-dark-accent/10 p-3 sm:p-4">
				<div class="flex flex-col gap-4 overflow-hidden rounded-3xl border border-white/10 bg-gradient-to-br from-[#1b44a0] via-[#112e68] to-[#0a1b42] p-4 sm:flex-row sm:items-stretch sm:p-5">
					<div class="relative h-40 w-32 shrink-0 self-center overflow-hidden rounded-2xl bg-gradient-to-br from-secondary/80 to-[#1b3a8a] sm:h-44 sm:w-36 sm:self-auto">
						{#if photoOf(p)}
							<img src={photoOf(p)} alt={p.first_name} class="h-full w-full object-cover" />
						{:else}
							<span class="font-clash absolute inset-0 flex items-center justify-center text-5xl text-[#ffffffe6]">{initials(p)}</span>
						{/if}
					</div>
					<div class="min-w-0 flex-1">
						<div class="flex items-start justify-between gap-3">
							<div class="min-w-0">
								<h2 class="font-clash truncate text-2xl font-semibold text-[#ffffff] sm:text-3xl">{p.first_name} {p.last_name}</h2>
								<p class="mt-0.5 text-base font-semibold text-secondary">{p.preferred_position || 'Poste à définir'}</p>
							</div>
							<button onclick={close} class="shrink-0 rounded-full bg-white/10 p-2 text-[#ffffffb3] hover:bg-white/20 hover:text-[#ffffff]" aria-label="Fermer">✕</button>
						</div>
						<div class="mt-3 flex flex-wrap items-center gap-x-5 gap-y-2 text-sm text-[#ffffffcc]">
							{#if p.nationality}<span>🌍 {p.nationality}</span>{/if}
							{#if age(p.birth_date)}<span>🎂 {fmtDate(p.birth_date)} ({age(p.birth_date)} ans)</span>{/if}
							{#if ev.height}<span>📏 {ev.height} cm</span>{/if}
							{#if ev.weight}<span>⚖️ {ev.weight} kg</span>{/if}
						</div>
						<div class="mt-2 space-y-1 text-sm text-[#ffffffcc]">
							{#if ev.foot}<p>Pied dominant : <b class="text-[#ffffff]">{ev.foot}</b></p>{/if}
							<p>Club actuel : <b class="text-[#ffffff]">{p.current_club || '—'}</b>{#if p.division} <span class="text-[#ffffff99]">({p.division})</span>{/if}</p>
						</div>
						<div class="mt-3 flex flex-wrap items-center gap-2">
							<span class="rounded-lg bg-[#1d4ed8]/40 px-3 py-1 text-xs font-semibold text-blue-100 ring-1 ring-blue-300/30">Numéro BSA : {bsaNumber(p)}</span>
							<span class="inline-flex items-center gap-2 rounded-full px-3 py-1 text-xs font-medium {stageOf(p).badge}">
								<span class="h-2 w-2 rounded-full {stageOf(p).dot}"></span>{stageOf(p).short}
							</span>
						</div>
					</div>
				</div>

				<div class="mt-4 flex flex-wrap gap-2">
					<form method="POST" action="/admin?/updateStatus" use:enhance class="flex gap-2">
						<input type="hidden" name="id" value={p.id} />
						<select name="status" value={p.status} class="rounded-xl border border-dark-accent/10 px-3 py-2 text-sm">
							<option value="pending">En attente</option>
							<option value="accepted">Accepté (envoie l'email)</option>
							<option value="rejected">Refusé (envoie l'email)</option>
						</select>
						<button class="rounded-xl bg-dark px-4 py-2 text-sm font-medium text-white"
							onclick={(e) => { if (!confirm('Changer le statut peut envoyer un email au joueur. Continuer ?')) e.preventDefault(); }}
							>Appliquer</button>
					</form>
					<form method="POST" action="/admin?/setInactive" use:enhance={({ cancel }) => {
						if (p.stage !== 'left' && !confirm(p.first_name + ' ne souhaite plus continuer avec nous ? Le joueur reste dans la base de données mais sort de tous les suivis (présences, paiements, stats).')) { cancel(); return; }
						return async ({ result, update }) => {
							if (result.type === 'failure') alert(String((result.data as any)?.error ?? 'Erreur'));
							await update({ reset: false });
						};
					}}>
						<input type="hidden" name="id" value={p.id} />
						<input type="hidden" name="inactive" value={p.stage === 'left' ? 'false' : 'true'} />
						<button class="rounded-xl px-4 py-2 text-sm font-medium {p.stage === 'left' ? 'bg-green-100 text-green-700 hover:bg-green-200' : 'bg-red-50 text-red-600 hover:bg-red-100'}">{p.stage === 'left' ? 'Réactiver' : 'Ne souhaite plus continuer'}</button>
					</form>
					{#if p.status !== 'accepted' && (p.stage !== 'archived' || p.archived === true)}
						<form method="POST" action="/admin?/archivePlayer" use:enhance={() => async ({ result, update }) => {
							if (result.type === 'failure') alert(String((result.data as any)?.error ?? 'Erreur'));
							await update({ reset: false });
						}}>
							<input type="hidden" name="id" value={p.id} />
							<input type="hidden" name="archived" value={p.stage === 'archived' ? 'false' : 'true'} />
							<button class="rounded-xl bg-[#f4f5f7] px-4 py-2 text-sm font-medium text-dark-accent hover:bg-[#eceef1]">{p.stage === 'archived' ? 'Désarchiver' : 'Archiver'}</button>
						</form>
					{/if}
					{#if true}
						<form method="POST" action="/admin?/updateVenue" use:enhance>
							<input type="hidden" name="id" value={p.id} />
							<select
								name="venue"
								value={p.venue === true ? 'true' : p.venue === false ? 'false' : ''}
								onchange={(e) => e.currentTarget.form?.requestSubmit()}
								class="rounded-xl border px-3 py-2 text-sm font-medium {p.venue === true ? 'border-green-300 bg-green-50 text-green-700' : p.venue === false ? 'border-red-300 bg-red-50 text-red-600' : 'border-dark-accent/10'}"
							>
								<option value="">Venue : —</option>
								<option value="true">Venu</option>
								<option value="false">Pas venu</option>
							</select>
						</form>
					{/if}
				</div>

				<nav class="mt-4 flex gap-1 overflow-x-auto text-sm">
					{#each [['resume', 'Profil'], ['dossier', 'Dossier'], ['paiements', 'Paiements'], ['presences', 'Présences']] as [k, l]}
						<button
							onclick={() => (tab = k as any)}
							class="whitespace-nowrap rounded-full px-4 py-1.5 font-medium {tab === k ? 'bg-secondary text-[#0a1630]' : 'text-dark-accent hover:bg-dark-accent/10'}"
							>{l}</button
						>
					{/each}
				</nav>
			</div>

			<div class="p-3 sm:p-4">
				{#if tab === 'resume'}
					<form
						method="POST"
						action="/admin?/updateEvaluation"
						use:enhance={() => {
							evSaving = true;
							evSaved = false;
							return async ({ result, update }) => {
								evSaving = false;
								if (result.type === 'failure') alert(String((result.data as any)?.error ?? 'Erreur'));
								else evSaved = true;
								await update({ reset: false });
							};
						}}
						oninput={() => (evSaved = false)}
					>
						<input type="hidden" name="id" value={p.id} />
						<div class="grid gap-4 md:grid-cols-2 xl:grid-cols-3">
							<!-- Informations générales -->
							<section class="bsa-fc rounded-2xl border p-4">
								<h3 class="mb-3 flex items-center gap-2 text-sm font-semibold text-white"><span class="text-secondary">ⓘ</span> Informations générales</h3>
								<dl class="space-y-2 text-sm">
									{#each [['Email', p.email], ['Téléphone', p.phone], ['Instagram', p.instagram], ['Genre', p.gender], ['Naissance', fmtDate(p.birth_date)], ['Lieu', p.birth_place], ['Adresse', [p.address, p.postal_code].filter(Boolean).join(', ')], ['Origine', p.type === 'talent_days' ? 'Talent Day' : 'Faire un essai']] as [l, v]}
										<div class="flex justify-between gap-3"><dt class="shrink-0 text-dark-accent">{l}</dt><dd class="min-w-0 truncate text-right font-medium text-dark">{show(v)}</dd></div>
									{/each}
								</dl>
								<div class="mt-4 grid grid-cols-3 gap-2 text-xs">
									<label class="text-dark-accent">Taille (cm)<input type="number" name="height" min="100" max="230" bind:value={ev.height} class="mt-1 w-full rounded-lg border px-2 py-1.5 text-sm" /></label>
									<label class="text-dark-accent">Poids (kg)<input type="number" name="weight" min="20" max="150" bind:value={ev.weight} class="mt-1 w-full rounded-lg border px-2 py-1.5 text-sm" /></label>
									<label class="text-dark-accent">Pied
										<select name="foot" bind:value={ev.foot} class="mt-1 w-full rounded-lg border px-2 py-1.5 text-sm">
											<option value="">—</option><option>Droit</option><option>Gauche</option><option>Les deux</option>
										</select>
									</label>
								</div>
								<div class="mt-4 flex flex-wrap gap-2">
									{#if p.id_card_front}<a target="_blank" href={`/admin/id-card/${p.id_card_front}`} class="rounded-lg border border-dark-accent/20 px-3 py-1.5 text-xs text-dark hover:bg-dark-accent/10">Carte d'identité (recto)</a>{/if}
									{#if p.id_card_back}<a target="_blank" href={`/admin/id-card/${p.id_card_back}`} class="rounded-lg border border-dark-accent/20 px-3 py-1.5 text-xs text-dark hover:bg-dark-accent/10">Carte d'identité (verso)</a>{/if}
								</div>
							</section>

							<!-- Profil technique -->
							<section class="bsa-fc rounded-2xl border p-4">
								<h3 class="mb-1 flex items-center gap-2 text-sm font-semibold text-white"><span class="text-secondary">⚽</span> Profil technique</h3>
								<p class="mb-3 text-[11px] text-dark-accent">Saisie manuelle · sera alimenté par la technologie</p>
								<svg viewBox="0 0 120 120" class="mx-auto mb-3 h-44 w-44">
									{#each [25, 50, 75, 100] as g}<polygon points={radarRing(g)} fill="none" stroke="currentColor" class="text-dark-accent/30" stroke-width="0.5" />{/each}
									{#each TECH as _, i}<line x1="60" y1="60" x2={radarPoint(i, 100)[0]} y2={radarPoint(i, 100)[1]} stroke="currentColor" class="text-dark-accent/30" stroke-width="0.5" />{/each}
									<polygon points={radarPoly} fill="rgba(34,197,94,0.3)" stroke="#22c55e" stroke-width="1.6" stroke-linejoin="round" style="transition: all .3s" />
									{#each TECH as [, label], i}<text x={radarPoint(i, 100, 54)[0]} y={radarPoint(i, 100, 54)[1] + 2} text-anchor="middle" font-size="5.5" fill="currentColor" class="text-dark-accent">{label}</text>{/each}
								</svg>
								<div class="space-y-3">
									{#each TECH as [k, label, color]}
										<div>
											<div class="mb-1 flex items-center justify-between text-sm">
												<span class="text-white/90">{label}</span>
												<input type="number" name={`t_${k}`} min="0" max="100" bind:value={ev.technique[k]} class="w-14 rounded-md border px-1.5 py-0.5 text-right text-sm font-semibold" />
											</div>
											<input type="range" min="0" max="100" bind:value={ev.technique[k]} class="h-1.5 w-full cursor-pointer accent-secondary" aria-label={label} />
											<div class="mt-1 h-1.5 overflow-hidden rounded-full bg-white/10"><div class="h-full rounded-full {color}" style={`width:${ev.technique[k]}%`}></div></div>
										</div>
									{/each}
								</div>
							</section>

							<!-- Évaluation globale -->
							<section class="bsa-fc rounded-2xl border p-4 md:col-span-2 xl:col-span-1">
								<h3 class="mb-3 flex items-center gap-2 text-sm font-semibold text-white"><span class="text-secondary">♛</span> Évaluation globale BSA</h3>
								<div class="flex items-center gap-4">
									<div class="relative h-28 w-28 shrink-0">
										<svg viewBox="0 0 100 100" class="h-full w-full -rotate-90">
											<circle cx="50" cy="50" r="44" fill="none" stroke="rgba(255,255,255,0.1)" stroke-width="9" />
											<circle cx="50" cy="50" r="44" fill="none" stroke="#22c55e" stroke-width="9" stroke-linecap="round" stroke-dasharray={CIRC} stroke-dashoffset={CIRC * (1 - Math.min(100, Math.max(0, Number(ev.global) || 0)) / 100)} style="transition: stroke-dashoffset .4s" />
										</svg>
										<div class="absolute inset-0 flex flex-col items-center justify-center">
											<span class="font-clash text-3xl font-semibold text-white">{ev.global || 0}</span>
											<span class="text-[11px] text-dark-accent">/100</span>
										</div>
									</div>
									<div class="min-w-0 flex-1 space-y-1.5 text-sm text-white/90">
										<label class="block text-xs text-dark-accent">Note globale
											<input type="number" name="global" min="0" max="100" bind:value={ev.global} class="mt-1 w-full rounded-lg border px-2 py-1.5 text-sm font-semibold" />
										</label>
										<label class="block text-xs text-dark-accent">Potentiel
											<select name="potential" bind:value={ev.potential} class="mt-1 w-full rounded-lg border px-2 py-1.5 text-sm">
												<option value="">—</option>
												{#each POTENTIALS as o}<option>{o}</option>{/each}
											</select>
										</label>
									</div>
								</div>
								<label class="mt-3 block text-xs text-dark-accent">Niveau actuel
									<input name="level" bind:value={ev.level} placeholder="Ex. Deuxième Provinciale" class="mt-1 w-full rounded-lg border px-2 py-1.5 text-sm" />
								</label>
							</section>

							<!-- Objectifs de développement -->
							<section class="bsa-fc rounded-2xl border p-4 md:col-span-2">
								<h3 class="mb-3 flex items-center gap-2 text-sm font-semibold text-white"><span class="text-secondary">◎</span> Objectifs de développement</h3>
								<ul class="mb-3 grid gap-1.5 text-sm text-white/90 sm:grid-cols-2">
									{#each objectiveList as o}<li class="flex items-start gap-2"><span class="mt-0.5 text-green-400">✔</span>{o}</li>
									{:else}<li class="text-dark-accent">Aucun objectif pour l'instant.</li>{/each}
								</ul>
								<textarea name="objectives" rows="3" bind:value={ev.objectives} placeholder="Un objectif par ligne (ex. Améliorer la prise de décision)" class="w-full rounded-lg border px-3 py-2 text-sm"></textarea>
								<div class="mt-3">
									<div class="mb-1 flex items-center justify-between text-xs text-dark-accent">
										<span>Progression globale</span>
										<span class="flex items-center gap-1"><input type="number" name="progress" min="0" max="100" bind:value={ev.progress} class="w-14 rounded-md border px-1.5 py-0.5 text-right text-sm font-semibold" />%</span>
									</div>
									<div class="h-2 overflow-hidden rounded-full bg-white/10"><div class="h-full rounded-full bg-gradient-to-r from-green-500 to-secondary" style={`width:${Math.min(100, Math.max(0, Number(ev.progress) || 0))}%`}></div></div>
								</div>
							</section>

							<!-- Statistiques de saison -->
							<section class="bsa-fc rounded-2xl border p-4">
								<h3 class="mb-3 flex items-center gap-2 text-sm font-semibold text-white"><span class="text-secondary">📈</span> Statistiques de saison</h3>
								<div class="space-y-3">
									{#each [['games', 'Matchs', 'bg-blue-500'], ['goals', 'Buts', 'bg-green-500'], ['assists', 'Passes déc.', 'bg-secondary']] as [k, label, color]}
										<div>
											<div class="mb-1 flex items-center justify-between text-sm">
												<span class="text-white/90">{label}</span>
												<input type="number" name={k} min="0" max="999" bind:value={ev[k as 'games' | 'goals' | 'assists']} class="w-16 rounded-md border px-1.5 py-0.5 text-right text-sm font-semibold" />
											</div>
											<div class="h-2 overflow-hidden rounded-full bg-white/10"><div class="h-full rounded-full {color}" style={`width:${Math.min(100, ((Number(ev[k as 'games' | 'goals' | 'assists']) || 0) / maxStat) * 100)}%`}></div></div>
										</div>
									{/each}
								</div>
							</section>

							<!-- Présences -->
							<section class="bsa-fc rounded-2xl border p-4">
								<h3 class="mb-3 flex items-center gap-2 text-sm font-semibold text-white"><span class="text-secondary">✔</span> Présences</h3>
								<div class="flex items-center gap-4">
									<div class="relative h-24 w-24 shrink-0">
										<svg viewBox="0 0 100 100" class="h-full w-full -rotate-90">
											<circle cx="50" cy="50" r="40" fill="none" stroke="rgba(239,68,68,0.3)" stroke-width="13" />
											<circle cx="50" cy="50" r="40" fill="none" stroke="#22c55e" stroke-width="13" stroke-linecap="round" stroke-dasharray={2 * Math.PI * 40} stroke-dashoffset={2 * Math.PI * 40 * (1 - (presStats.rate ?? 0) / 100)} />
										</svg>
										<div class="absolute inset-0 flex items-center justify-center font-clash text-xl font-semibold text-white">{presStats.rate === null ? '—' : `${presStats.rate}%`}</div>
									</div>
									<div class="text-sm text-white/90">
										<p><b class="text-green-400">{presStats.present}</b> présent</p>
										<p><b class="text-red-400">{presStats.absent}</b> absent</p>
										<p class="text-xs text-dark-accent">{presStats.total} séances</p>
									</div>
								</div>
								<div class="mt-3 flex h-16 items-end gap-1.5">
									{#each presStats.months as m}
										<div class="flex flex-1 flex-col items-center gap-1">
											<div class="flex h-10 w-full items-end rounded bg-white/10"><div class="w-full rounded {m.pct === null ? '' : m.pct >= 75 ? 'bg-green-500' : m.pct >= 50 ? 'bg-amber-400' : 'bg-red-400'}" style={`height:${m.pct ?? 0}%`}></div></div>
											<span class="text-[10px] text-dark-accent">{shortMonth(m.k)}</span>
										</div>
									{/each}
								</div>
							</section>

							<!-- Paiements -->
							<section class="bsa-fc rounded-2xl border p-4 md:col-span-2 xl:col-span-3">
								<h3 class="mb-3 flex items-center justify-between gap-2 text-sm font-semibold text-white"><span class="flex items-center gap-2"><span class="text-secondary">€</span> Paiements · 12 derniers mois</span><span class="text-xs font-normal text-dark-accent">{payStats.paid}/12 payés</span></h3>
								<div class="grid grid-cols-6 gap-2 sm:grid-cols-12">
									{#each payStats.months as m}
										<div class="rounded-lg py-2 text-center text-[11px] font-medium {m.paid ? 'bg-green-500/20 text-green-400' : 'bg-red-500/15 text-red-400'}">
											{shortMonth(m.k)}<br />{m.paid ? '✓' : '·'}
										</div>
									{/each}
								</div>
							</section>
						</div>

						<div class="sticky bottom-0 -mx-1 mt-4 flex items-center justify-end gap-3 rounded-2xl border border-dark-accent/10 bg-white p-3 shadow-lg">
							{#if evSaved}<span class="text-sm text-green-400">✓ Enregistré</span>{/if}
							<button disabled={evSaving} class="rounded-xl bg-secondary px-5 py-2 text-sm font-semibold text-[#0a1630] disabled:opacity-60">{evSaving ? 'Enregistrement…' : 'Enregistrer la fiche'}</button>
						</div>
					</form>
				{:else if tab === 'dossier'}
					{#if !p.hasDossier}
						<div class="rounded-2xl bg-blue-50 p-5 text-sm text-blue-800">
							{p.status === 'accepted'
								? "Le joueur est accepté mais n'a pas encore rempli le formulaire de dossier."
								: "Le dossier est demandé uniquement après l'acceptation."}
						</div>
					{:else}
						<div class="space-y-5">
							{#each DOSSIER_SECTIONS as sec}
								{@const rows = sec.fields.filter(([k]) => p.dossier[k] !== undefined && p.dossier[k] !== '' && p.dossier[k] !== null)}
								{#if rows.length}
									<section class="rounded-2xl border border-dark-accent/10 p-4">
										<h3 class="mb-3 text-sm font-semibold text-dark">{sec.title}</h3>
										<dl class="space-y-3 text-sm">
											{#each rows as [k, l]}
												<div>
													<dt class="text-xs uppercase text-dark-accent">{l}</dt>
													<dd class="font-medium text-dark">
														{#if k === 'photo_club'}
															<a target="_blank" href={`/admin/id-card/${p.dossier[k]}`}>
																<img src={`/admin/id-card/${p.dossier[k]}`} alt="Photo club" class="mt-1 h-40 rounded-xl object-cover" />
															</a>
														{:else}{show(p.dossier[k])}{/if}
													</dd>
												</div>
											{/each}
										</dl>
									</section>
								{/if}
							{/each}
							<p class="text-xs text-dark-accent">Soumis le {fmtDate(p.dossier.soumis_le)}</p>
						</div>
					{/if}
				{:else if tab === 'paiements'}
					{@const total = p.paiements.reduce((s: number, e: any) => s + (e.montant ?? 0), 0)}
					<div class="mb-4 flex items-center justify-between rounded-2xl bg-[#f4f5f7] p-4 text-sm">
						<span>Total payé</span><span class="text-xl font-semibold text-dark">{total} €</span>
					</div>
					<ul class="mb-6 divide-y divide-dark-accent/10 rounded-2xl border border-dark-accent/10 text-sm">
						{#each [...p.paiements].filter((x) => x.type !== 'rappel' && x.type !== 'note').reverse() as e}
							<li class="flex items-center justify-between px-4 py-3">
								<span>
									<span class="font-medium text-dark">{e.type === 'annuel' ? 'Cotisation annuelle' : monthLabel(e.mois)}</span>
									<span class="text-dark-accent"> · payé le {fmtDate(e.date)}</span>{#if e.note}<span class="ml-1 rounded bg-yellow-50 px-2 py-0.5 text-xs text-yellow-800">📝 {e.note}</span>{/if}
								</span>
								<span class="flex items-center gap-3">
									<b>{e.montant} €</b>
									<form method="POST" action="/admin?/deletePayment" use:enhance>
										<input type="hidden" name="id" value={p.id} /><input type="hidden" name="entry" value={e.id} />
										<button class="text-xs text-red-600" onclick={(ev) => { if (!confirm('Supprimer ce paiement ?')) ev.preventDefault(); }}>Supprimer</button>
									</form>
								</span>
							</li>
						{:else}
							<li class="px-4 py-6 text-center text-dark-accent">Aucun paiement enregistré.</li>
						{/each}
					</ul>
					<form method="POST" action="/admin?/sendPaymentReminder" use:enhance={({ cancel }) => {
						if (!confirm('Envoyer un rappel de paiement par email à ' + p.first_name + ' ?')) { cancel(); return; }
						return async ({ result, update }) => {
							if (result.type === 'failure') alert(String((result.data as any)?.error ?? 'Erreur'));
							await update({ reset: false });
						};
					}} class="mb-4 flex flex-wrap items-end gap-3 rounded-2xl bg-amber-50 p-4 text-sm">
						<input type="hidden" name="id" value={p.id} />
						<label class="text-xs text-amber-900">Mois à rappeler
							<input type="month" name="mois" value={thisMonth} class="mt-1 block rounded-xl border border-amber-200 bg-white px-3 py-2 text-sm text-dark" />
						</label>
						<button class="rounded-xl bg-amber-500 px-4 py-2 font-medium text-white hover:bg-amber-600">✉ Envoyer un rappel par email</button>
						{#each p.paiements.filter((x: any) => x.type === 'rappel').slice(-1) as r}
							<span class="text-xs text-amber-900">Dernier rappel : {fmtDate(r.date)} ({monthLabel(r.mois)})</span>
						{/each}
					</form>
					<form method="POST" action="/admin?/savePayments" use:enhance class="space-y-3 rounded-2xl border border-dark-accent/10 p-4 text-sm">
						<h3 class="font-semibold text-dark">Enregistrer un paiement</h3>
						<input type="hidden" name="paid" value={p.id} />
						<div class="flex flex-wrap gap-3">
							<select name="type" bind:value={payType} class="rounded-xl border border-dark-accent/10 px-3 py-2">
								<option value="mensuel">Mensualité ({fee(p)} €)</option>
								<option value="annuel">Cotisation annuelle ({FEES.annual} €)</option>
							</select>
							{#if payType === 'mensuel'}<input type="month" name="mois" value={thisMonth} class="rounded-xl border border-dark-accent/10 px-3 py-2" />{/if}
							<input type="date" name="date" value={today} required class="rounded-xl border border-dark-accent/10 px-3 py-2" />
						</div>
						<button class="rounded-xl bg-green-600 px-4 py-2 font-medium text-white">Marquer comme payé</button>
					</form>
				{:else}
					{@const list = presenceList(p)}
					{@const nb = list.filter(([, v]) => v === 'present').length}
					<div class="mb-4 grid grid-cols-3 gap-3 text-center text-sm">
						<div class="rounded-2xl bg-[#f4f5f7] p-3"><div class="text-xl font-semibold text-dark">{list.length}</div>Séances</div>
						<div class="rounded-2xl bg-green-50 p-3"><div class="text-xl font-semibold text-green-700">{nb}</div>Présent</div>
						<div class="rounded-2xl bg-red-50 p-3"><div class="text-xl font-semibold text-red-600">{list.length - nb}</div>Absent</div>
					</div>
					<ul class="mb-6 divide-y divide-dark-accent/10 rounded-2xl border border-dark-accent/10 text-sm">
						{#each list as [d, v]}
							<li class="flex items-center justify-between px-4 py-3">
								<span class="font-medium text-dark">{new Date(d).toLocaleDateString('fr-BE', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' })}</span>
								<span class="rounded-full px-3 py-1 text-xs font-medium {v === 'present' ? 'bg-green-100 text-green-700' : 'bg-red-100 text-red-600'}">{v === 'present' ? 'Présent' : 'Absent'}</span>
							</li>
						{:else}
							<li class="px-4 py-6 text-center text-dark-accent">Aucune présence enregistrée.</li>
						{/each}
					</ul>
					<form method="POST" action="/admin?/savePresences" use:enhance class="flex flex-wrap items-end gap-3 rounded-2xl border border-dark-accent/10 p-4 text-sm">
						<label>Date<input type="date" name="date" value={today} required class="mt-1 block rounded-xl border border-dark-accent/10 px-3 py-2" /></label>
						<button name={`s_${p.id}`} value="present" class="rounded-xl bg-green-600 px-4 py-2 font-medium text-white">Présent</button>
						<button name={`s_${p.id}`} value="absent" class="rounded-xl bg-red-500 px-4 py-2 font-medium text-white">Absent</button>
					</form>
				{/if}
			</div>
		</section>
	</div>
{/if}
