<script lang="ts">
	import Donut from '$lib/components/admin/charts/Donut.svelte';
	import BarChart from '$lib/components/admin/charts/BarChart.svelte';
	import HBars from '$lib/components/admin/charts/HBars.svelte';
	import ChartCard from '$lib/components/admin/charts/Card.svelte';

	let { data } = $props();

	const isFemale = (g: string) => ['fille', 'femme', 'female', 'f', 'girl', 'woman'].includes((g ?? '').toLowerCase());
	const norm = (s: string) => (s ?? '').normalize('NFD').replace(/[̀-ͯ]/g, '').toLowerCase();
	const initials = (p: any) => `${p.first_name?.[0] ?? ''}${p.last_name?.[0] ?? ''}`.toUpperCase();
	const photoOf = (p: any) => (p.dossier?.photo_club ? `/admin/id-card/${p.dossier.photo_club}` : null);
	const age = (d: string) => (d ? Math.floor((Date.now() - new Date(d).getTime()) / 31557600000) : null);
	const statOf = (p: any, k: string) => Number((p.siteProfile ?? p.stats)?.[k] ?? p.stats?.[k]) || 0;
	const noteOf = (p: any) => Number(p.stats?.evaluation?.global) || 0;

	let gender = $state<'all' | 'fille' | 'garcon'>('all');
	let search = $state('');
	let sort = $state<'note' | 'buts' | 'passes' | 'matchs'>('note');
	let pageNum = $state(1);
	const SIZE = 10;

	let members = $derived(data.players.filter((p: any) => p.stage === 'complete'));
	let filtered = $derived(
		members.filter(
			(p: any) =>
				(gender === 'all' || (gender === 'fille') === isFemale(p.gender)) &&
				norm(`${p.first_name} ${p.last_name}`).includes(norm(search.trim()))
		)
	);
	let ranked = $derived(
		[...filtered].sort((a: any, b: any) =>
			sort === 'note' ? noteOf(b) - noteOf(a) : sort === 'buts' ? statOf(b, 'goals') - statOf(a, 'goals') : sort === 'passes' ? statOf(b, 'assists') - statOf(a, 'assists') : statOf(b, 'games') - statOf(a, 'games')
		)
	);
	let pageCount = $derived(Math.max(1, Math.ceil(ranked.length / SIZE)));
	let paged = $derived(ranked.slice((pageNum - 1) * SIZE, pageNum * SIZE));
	$effect(() => {
		gender; search; sort;
		pageNum = 1;
	});

	let goals = $derived(filtered.reduce((a: number, p: any) => a + statOf(p, 'goals'), 0));
	let assists = $derived(filtered.reduce((a: number, p: any) => a + statOf(p, 'assists'), 0));
	let games = $derived(filtered.reduce((a: number, p: any) => a + statOf(p, 'games'), 0));
	let rated = $derived(filtered.filter((p: any) => noteOf(p) > 0));
	let avgNote = $derived(rated.length ? Math.round(rated.reduce((a: number, p: any) => a + noteOf(p), 0) / rated.length) : 0);

	let topGoals = $derived(
		filtered.map((p: any) => ({ label: `${p.first_name} ${p.last_name}`, value: statOf(p, 'goals') })).filter((x: any) => x.value > 0).sort((a: any, b: any) => b.value - a.value).slice(0, 6)
	);
	let topAssists = $derived(
		filtered.map((p: any) => ({ label: `${p.first_name} ${p.last_name}`, value: statOf(p, 'assists') })).filter((x: any) => x.value > 0).sort((a: any, b: any) => b.value - a.value).slice(0, 6)
	);
	let totals = $derived([
		{ label: 'Matchs', value: games, color: '#3b82f6' },
		{ label: 'Buts', value: goals, color: '#22c55e' },
		{ label: 'Passes déc.', value: assists, color: '#f4b400' }
	]);
	let positions = $derived.by(() => {
		const palette = ['#3b82f6', '#22c55e', '#f4b400', '#c084fc', '#f87171', '#14b8a6', '#94a3b8'];
		const m = new Map<string, number>();
		for (const p of filtered) {
			const k = String(p.preferred_position || 'N/A').split(/[_/ ]/)[0] || 'N/A';
			m.set(k, (m.get(k) ?? 0) + 1);
		}
		return [...m.entries()].sort((a, b) => b[1] - a[1]).slice(0, 7).map(([label, value], i) => ({ label, value, color: palette[i % palette.length] }));
	});
	let noteBars = $derived(
		[['<50', 0, 49], ['50s', 50, 59], ['60s', 60, 69], ['70s', 70, 79], ['80s', 80, 89], ['90+', 90, 100]].map(([label, lo, hi]) => ({
			label: label as string,
			value: rated.filter((p: any) => noteOf(p) >= (lo as number) && noteOf(p) <= (hi as number)).length
		}))
	);
	const ringColor = (n: number) => (n >= 80 ? '#22c55e' : n >= 60 ? '#f4b400' : '#f87171');
</script>

<div class="space-y-4">
	<div class="grid grid-cols-2 gap-3 lg:grid-cols-4">
		<div class="rounded-2xl border-l-4 border-l-blue-500 bg-white px-4 py-3 shadow-sm"><p class="text-xs text-dark-accent">Talents</p><p class="font-clash text-2xl text-dark">{filtered.length}</p></div>
		<div class="rounded-2xl border-l-4 border-l-green-500 bg-white px-4 py-3 shadow-sm"><p class="text-xs text-dark-accent">Note moyenne</p><p class="font-clash text-2xl text-dark">{avgNote || '—'}<span class="text-sm text-dark-accent">/100</span></p></div>
		<div class="rounded-2xl border-l-4 border-l-secondary bg-white px-4 py-3 shadow-sm"><p class="text-xs text-dark-accent">Buts</p><p class="font-clash text-2xl text-dark">{goals}</p></div>
		<div class="rounded-2xl border-l-4 border-l-purple-400 bg-white px-4 py-3 shadow-sm"><p class="text-xs text-dark-accent">Passes décisives</p><p class="font-clash text-2xl text-dark">{assists}</p></div>
	</div>

	<div class="grid grid-cols-1 gap-4 md:grid-cols-2 xl:grid-cols-4">
		<ChartCard title="Top buteurs"><HBars data={topGoals} color="#22c55e" /></ChartCard>
		<ChartCard title="Top passeurs"><HBars data={topAssists} color="#f4b400" /></ChartCard>
		<ChartCard title="Notes globales" sub="répartition"><BarChart data={noteBars} height={120} color="#22c55e" /></ChartCard>
		<ChartCard title="Postes"><Donut data={positions} size={92} /></ChartCard>
	</div>
	<div class="grid grid-cols-1 gap-4 md:grid-cols-3">
		<ChartCard title="Totaux de saison" class="md:col-span-1"><BarChart data={totals} height={120} color="#3b82f6" /></ChartCard>
		<div class="flex flex-wrap items-center gap-3 rounded-2xl bg-white p-4 shadow-sm md:col-span-2">
			<select bind:value={gender} class="rounded-xl border border-dark-accent/10 bg-white px-4 py-2 text-sm text-dark">
				<option value="all">Tous</option><option value="fille">Filles</option><option value="garcon">Garçons</option>
			</select>
			<select bind:value={sort} class="rounded-xl border border-dark-accent/10 bg-white px-4 py-2 text-sm text-dark">
				<option value="note">Trier : note globale</option><option value="buts">Trier : buts</option><option value="passes">Trier : passes</option><option value="matchs">Trier : matchs</option>
			</select>
			<input bind:value={search} placeholder="Rechercher un talent…" class="min-w-44 flex-1 rounded-xl border border-dark-accent/10 bg-white px-4 py-2 text-sm" />
		</div>
	</div>

	<div class="grid grid-cols-1 gap-3 sm:grid-cols-2 xl:grid-cols-5">
		{#each paged as p, i (p.id)}
			{@const n = noteOf(p)}
			<a href={`/admin/joueurs?joueur=${p.id}`} class="group flex flex-col overflow-hidden rounded-2xl bg-white shadow-sm transition hover:-translate-y-0.5 hover:shadow-md">
				<div class="relative h-36 bg-gradient-to-br from-secondary/70 to-[#1b44a0]">
					{#if photoOf(p)}<img src={photoOf(p)} alt="" class="h-full w-full object-cover" />{:else}<span class="font-clash absolute inset-0 flex items-center justify-center text-4xl text-white/90">{initials(p)}</span>{/if}
					{#if sort === 'note' && (pageNum - 1) * SIZE + i < 3 && n > 0}<span class="absolute left-2 top-2 rounded-full bg-secondary px-2 py-0.5 text-[11px] font-bold text-[#0a1630]">TOP {(pageNum - 1) * SIZE + i + 1}</span>{/if}
					<span class="absolute bottom-2 right-2 flex h-11 w-11 items-center justify-center rounded-full border-[3px] bg-[#0a1b42]/85 text-sm font-bold text-white" style={`border-color:${n ? ringColor(n) : 'rgba(255,255,255,.3)'}`}>{n || '—'}</span>
				</div>
				<div class="p-3">
					<p class="font-clash truncate text-sm text-dark">{p.first_name} {p.last_name}</p>
					<p class="truncate text-xs font-semibold text-secondary">{p.preferred_position || 'Poste à définir'}</p>
					<p class="truncate text-xs text-dark-accent">{[age(p.birth_date) ? `${age(p.birth_date)} ans` : null, p.current_club].filter(Boolean).join(' · ') || '—'}</p>
					<div class="mt-2 grid grid-cols-3 gap-1 text-center text-[11px]">
						<div class="rounded-lg bg-[#f4f5f7] py-1"><b class="block text-dark">{statOf(p, 'games')}</b><span class="text-dark-accent">M</span></div>
						<div class="rounded-lg bg-[#f4f5f7] py-1"><b class="block text-dark">{statOf(p, 'goals')}</b><span class="text-dark-accent">B</span></div>
						<div class="rounded-lg bg-[#f4f5f7] py-1"><b class="block text-dark">{statOf(p, 'assists')}</b><span class="text-dark-accent">PD</span></div>
					</div>
				</div>
			</a>
		{:else}
			<p class="col-span-full rounded-2xl bg-white p-8 text-center text-sm text-dark-accent shadow-sm">Aucun talent (seuls les membres au dossier complet apparaissent ici).</p>
		{/each}
	</div>

	{#if pageCount > 1}
		<div class="flex items-center justify-between text-sm text-dark-accent">
			<span>{(pageNum - 1) * SIZE + 1}–{Math.min(pageNum * SIZE, ranked.length)} sur {ranked.length}</span>
			<div class="flex gap-1">
				<button disabled={pageNum === 1} onclick={() => pageNum--} class="rounded-lg bg-white px-3 py-1.5 disabled:opacity-40">←</button>
				{#each Array(pageCount) as _, i}
					<button onclick={() => (pageNum = i + 1)} class="rounded-lg px-3 py-1.5 {pageNum === i + 1 ? 'bg-dark text-white' : 'bg-white'}">{i + 1}</button>
				{/each}
				<button disabled={pageNum === pageCount} onclick={() => pageNum++} class="rounded-lg bg-white px-3 py-1.5 disabled:opacity-40">→</button>
			</div>
		</div>
	{/if}
</div>
