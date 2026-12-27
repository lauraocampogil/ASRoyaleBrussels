<script lang="ts">
	// Colonnes verticales avec valeurs et libellés.
	type Bar = { label: string; value: number; color?: string };
	let {
		data,
		height = 140,
		color = '#f4b400',
		unit = '',
		highlight = -1
	}: { data: Bar[]; height?: number; color?: string; unit?: string; highlight?: number } = $props();
	let max = $derived(Math.max(1, ...data.map((d) => d.value)));
</script>

<div class="flex items-end gap-1.5" style={`height:${height}px`}>
	{#each data as d, i}
		{@const h = Math.round((d.value / max) * (height - 34))}
		<div class="flex min-w-0 flex-1 flex-col items-center justify-end gap-1" style="height:100%">
			<span class="text-[10px] font-semibold text-dark">{d.value ? `${d.value}${unit}` : ''}</span>
			<div class="w-full max-w-9 rounded-t-md transition-all duration-500" style={`height:${Math.max(d.value ? 3 : 0, h)}px;background:${d.color ?? color};opacity:${highlight >= 0 && i !== highlight ? 0.55 : 1}`}></div>
			<span class="w-full truncate text-center text-[10px] text-dark-accent">{d.label}</span>
		</div>
	{/each}
</div>
