<script lang="ts">
	// Courbe avec aire dégradée, points et valeurs.
	type Pt = { label: string; value: number };
	let { data, color = '#22c55e', unit = '' }: { data: Pt[]; color?: string; unit?: string } = $props();
	const W = 300;
	const H = 110;
	const PAD = { l: 14, r: 14, t: 16, b: 22 };
	const uid = `ag${Math.random().toString(36).slice(2, 8)}`;
	let max = $derived(Math.max(1, ...data.map((d) => d.value)));
	let pts = $derived(
		data.map((d, i) => ({
			...d,
			x: PAD.l + (data.length > 1 ? (i / (data.length - 1)) * (W - PAD.l - PAD.r) : (W - PAD.l - PAD.r) / 2),
			y: PAD.t + (1 - d.value / max) * (H - PAD.t - PAD.b)
		}))
	);
	let line = $derived(pts.map((p, i) => `${i ? 'L' : 'M'}${p.x.toFixed(1)},${p.y.toFixed(1)}`).join(' '));
	let area = $derived(pts.length ? `${line} L${pts[pts.length - 1].x.toFixed(1)},${H - PAD.b} L${pts[0].x.toFixed(1)},${H - PAD.b} Z` : '');
</script>

<svg viewBox={`0 0 ${W} ${H}`} class="w-full">
	<defs>
		<linearGradient id={uid} x1="0" y1="0" x2="0" y2="1">
			<stop offset="0%" stop-color={color} stop-opacity="0.45" />
			<stop offset="100%" stop-color={color} stop-opacity="0" />
		</linearGradient>
	</defs>
	{#each [0, 0.5, 1] as g}
		<line x1={PAD.l} x2={W - PAD.r} y1={PAD.t + g * (H - PAD.t - PAD.b)} y2={PAD.t + g * (H - PAD.t - PAD.b)} stroke="currentColor" class="text-dark-accent/30" stroke-opacity="0.3" stroke-width="0.5" stroke-dasharray="2 3" />
	{/each}
	{#if pts.length}
		<path d={area} fill={`url(#${uid})`} />
		<path d={line} fill="none" stroke={color} stroke-width="2" stroke-linejoin="round" stroke-linecap="round" />
		{#each pts as p}
			<circle cx={p.x} cy={p.y} r="3" fill={color} stroke="#fff" stroke-width="1" stroke-opacity="0.8" />
			<text x={p.x} y={p.y - 7} text-anchor="middle" font-size="8" font-weight="600" fill="currentColor" class="text-dark">{p.value}{unit}</text>
			<text x={p.x} y={H - 7} text-anchor="middle" font-size="8" fill="currentColor" class="text-dark-accent">{p.label}</text>
		{/each}
	{/if}
</svg>
