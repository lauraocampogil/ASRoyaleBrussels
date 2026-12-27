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

<div class="grid gap-4 lg:grid-cols-5">
	<!-- Classement des talents -->
	<section class="rounded-2xl bg-white p-3 shadow-sm sm:p-4 lg:col-span-3">
		<div class="mb-3 flex flex-wrap items-center gap-2">
			<input bind:value={search} placeholder="Rechercher…" class="min-w-32 flex-1 rounded-xl border border-dark-accent/10 bg-white px-3 py-2 text-sm" />
			<select bind:value={gender} class="rounded-xl border border-dark-accent/10 bg-white px-3 py-2 text-sm text-dark">
				<option value="all">Tous</option><option value="fille">Filles</option><option value="garcon">Garçons</option>
			</select>
			<select bind:value={sort} class="rounded-xl border border-dark-accent/10 bg-white px-3 py-2 text-sm text-dark">
				<option value="note">Note</option><option value="buts">Buts</option><option value="passes">Passes</option><option value="matchs">Matchs</option>
			</select>
		</div>

		<div class="mb-2 hidden grid-cols-[2rem_1fr_3rem_3.5rem_3.5rem_3.5rem] items-center gap-2 px-2 text-[11px] uppercase text-dark-accent sm:grid">
			<span>#</span><span>Joueur</span><span class="text-center">Note</span><span class="text-center">Matchs</span><span class="text-center">Buts</span><span class="text-center">Passes</span>
		</div>

		<div class="divide-y divide-dark-accent/10">
			{#each paged as p, i (p.id)}
				{@const n = noteOf(p)}
				{@const rank = (pageNum - 1) * SIZE + i + 1}
				<a href={`/admin/joueurs?joueur=${p.id}&from=talents`} class="grid grid-cols-[2rem_1fr_auto] items-center gap-2 rounded-xl px-2 py-1.5 transition-colors hover:bg-[#f4f5f7] sm:grid-cols-[2rem_1fr_3rem_3.5rem_3.5rem_3.5rem]">
					<span class="text-sm font-semibold {rank <= 3 && sort === 'note' && n ? 'text-secondary' : 'text-dark-accent'}">{rank}</span>
					<div class="flex min-w-0 items-center gap-2.5">
						{#if photoOf(p)}<img src={photoOf(p)} alt="" class="h-9 w-9 shrink-0 rounded-full object-cover" />{:else}<span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-dark text-[11px] font-semibold text-white">{initials(p)}</span>{/if}
						<div class="min-w-0 leading-tight">
							<p class="truncate text-sm font-medium text-dark">{p.first_name} {p.last_name}</p>
							<p class="truncate text-[11px] text-dark-accent"><span class="font-semibold text-secondary">{p.preferred_position || '—'}</span>{age(p.birth_date) ? ` · ${age(p.birth_date)} ans` : ''}</p>
						</div>
					</div>
					<span class="flex h-9 w-9 items-center justify-center justify-self-center rounded-full border-[3px] text-xs font-bold text-dark" style={`border-color:${n ? ringColor(n) : 'rgba(148,163,184,.4)'}`}>{n || '—'}</span>
					<span class="hidden text-center text-sm text-dark sm:block">{statOf(p, 'games')}</span>
					<span class="hidden text-center text-sm font-semibold text-green-600 sm:block">{statOf(p, 'goals')}</span>
					<span class="hidden text-center text-sm text-dark sm:block">{statOf(p, 'assists')}</span>
				</a>
			{:else}
				<p class="py-10 text-center text-sm text-dark-accent">Aucun talent (membres au dossier complet uniquement).</p>
			{/each}
		</div>

		{#if pageCount > 1}
			<div class="mt-3 flex items-center justify-between text-sm text-dark-accent">
				<span>{(pageNum - 1) * SIZE + 1}–{Math.min(pageNum * SIZE, ranked.length)} sur {ranked.length}</span>
				<div class="flex gap-1">
					<button disabled={pageNum === 1} onclick={() => pageNum--} class="rounded-lg bg-[#f4f5f7] px-3 py-1 disabled:opacity-40">←</button>
					{#each Array(pageCount) as _, i}
						<button onclick={() => (pageNum = i + 1)} class="rounded-lg px-3 py-1 {pageNum === i + 1 ? 'bg-dark text-white' : 'bg-[#f4f5f7]'}">{i + 1}</button>
					{/each}
					<button disabled={pageNum === pageCount} onclick={() => pageNum++} class="rounded-lg bg-[#f4f5f7] px-3 py-1 disabled:opacity-40">→</button>
				</div>
			</div>
		{/if}
	</section>

	<!-- Graphiques -->
	<div class="grid grid-cols-2 gap-3 lg:col-span-2 lg:content-start">
		<div class="col-span-2 grid grid-cols-3 gap-3">
			<div class="rounded-2xl bg-white px-3 py-2.5 text-center shadow-sm"><p class="font-clash text-xl text-dark">{filtered.length}</p><p class="text-[11px] text-dark-accent">Talents</p></div>
			<div class="rounded-2xl bg-white px-3 py-2.5 text-center shadow-sm"><p class="font-clash text-xl text-dark">{avgNote || '—'}</p><p class="text-[11px] text-dark-accent">Note moy.</p></div>
			<div class="rounded-2xl bg-white px-3 py-2.5 text-center shadow-sm"><p class="font-clash text-xl text-green-600">{goals}</p><p class="text-[11px] text-dark-accent">Buts</p></div>
		</div>
		<ChartCard title="Top buteurs"><HBars data={topGoals.slice(0, 4)} color="#22c55e" /></ChartCard>
		<ChartCard title="Top passeurs"><HBars data={topAssists.slice(0, 4)} color="#f4b400" /></ChartCard>
		<ChartCard title="Notes"><BarChart data={noteBars} height={110} color="#22c55e" /></ChartCard>
		<ChartCard title="Postes"><Donut data={positions.slice(0, 4)} size={72} thickness={16} /></ChartCard>
	</div>
</div>
