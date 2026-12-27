<script lang="ts">
	// Carte de graphique : titre, sous-titre, contenu.
	import type { Snippet } from 'svelte';
	let { title, sub = '', children, class: cls = '' }: { title: string; sub?: string; children: Snippet; class?: string } = $props();
</script>

<section class="rounded-2xl bg-white p-4 shadow-sm {cls}">
	<div class="mb-3 flex items-baseline justify-between gap-2">
		<h3 class="font-clash text-sm text-dark">{title}</h3>
		{#if sub}<span class="text-[11px] text-dark-accent">{sub}</span>{/if}
	</div>
	{@render children()}
</section>
