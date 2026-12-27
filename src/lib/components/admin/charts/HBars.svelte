<script lang="ts">
	// Barres horizontales classées (top buteurs, répartition…).
	type Row = { label: string; value: number; color?: string };
	let { data, color = '#3b82f6', unit = '', max: forcedMax }: { data: Row[]; color?: string; unit?: string; max?: number } = $props();
	let max = $derived(forcedMax ?? Math.max(1, ...data.map((d) => d.value)));
</script>

<div class="space-y-2.5">
	{#each data as d}
		<div>
			<div class="mb-1 flex justify-between gap-2 text-xs"><span class="truncate text-dark-accent">{d.label}</span><span class="font-semibold text-dark">{d.value}{unit}</span></div>
			<div class="h-2 overflow-hidden rounded-full bg-[#f4f5f7]"><div class="h-full rounded-full transition-all duration-500" style={`width:${Math.min(100, (d.value / max) * 100)}%;background:${d.color ?? color}`}></div></div>
		</div>
	{:else}
		<p class="text-xs text-dark-accent">Pas encore de données.</p>
	{/each}
</div>
