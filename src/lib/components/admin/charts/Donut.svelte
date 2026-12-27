<script lang="ts">
	// Anneau (donut) avec valeur au centre et légende optionnelle.
	type Slice = { label: string; value: number; color: string };
	let {
		data,
		size = 120,
		thickness = 14,
		center = '',
		sub = '',
		legend = true
	}: { data: Slice[]; size?: number; thickness?: number; center?: string | number; sub?: string; legend?: boolean } = $props();

	const R = 50 - 7;
	const C = 2 * Math.PI * R;
	let total = $derived(data.reduce((a, d) => a + Math.max(0, d.value), 0));
	let arcs = $derived.by(() => {
		let acc = 0;
		return data.map((d) => {
			const frac = total ? Math.max(0, d.value) / total : 0;
			const arc = { ...d, len: frac * C, off: -acc * C };
			acc += frac;
			return arc;
		});
	});
</script>

<div class="flex flex-wrap items-center gap-4">
	<div class="relative shrink-0" style={`width:${size}px;height:${size}px`}>
		<svg viewBox="0 0 100 100" class="h-full w-full -rotate-90">
			<circle cx="50" cy="50" r={R} fill="none" stroke="currentColor" class="text-dark-accent/30" stroke-opacity="0.35" stroke-width={thickness * 0.7} />
			{#each arcs as a}
				{#if a.len > 0}
					<circle cx="50" cy="50" r={R} fill="none" stroke={a.color} stroke-width={thickness} stroke-dasharray={`${Math.max(0, a.len - 0.8)} ${C}`} stroke-dashoffset={a.off} style="transition: stroke-dasharray .4s" />
				{/if}
			{/each}
		</svg>
		<div class="absolute inset-0 flex flex-col items-center justify-center text-center leading-tight">
			<span class="font-clash text-xl text-dark">{center === '' ? total : center}</span>
			{#if sub}<span class="text-[10px] text-dark-accent">{sub}</span>{/if}
		</div>
	</div>
	{#if legend}
		<ul class="min-w-0 flex-1 space-y-1.5 text-xs">
			{#each data as d}
				<li class="flex items-center justify-between gap-3">
					<span class="flex min-w-0 items-center gap-2 text-dark-accent"><span class="h-2.5 w-2.5 shrink-0 rounded-full" style={`background:${d.color}`}></span><span class="truncate">{d.label}</span></span>
					<span class="font-semibold text-dark">{d.value}</span>
				</li>
			{/each}
		</ul>
	{/if}
</div>
