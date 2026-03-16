<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	let { children, class: className = '' }: { children: Snippet; class?: string } = $props();
</script>

<h3 class={cn('text-base leading-tight font-semibold text-ink', className)}>
	{@render children()}
</h3>
