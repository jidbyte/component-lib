<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	let { children, class: className = '' }: { children: Snippet; class?: string } = $props();
</script>

<div class={cn('flex flex-col gap-0.5 bg-muted/40 py-4 pr-12 pl-6 dark:bg-surface/40', className)}>
	{@render children()}
</div>
