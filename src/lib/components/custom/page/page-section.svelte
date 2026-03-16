<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	let { children, class: className = '' }: { children: Snippet; class?: string } = $props();
</script>

<div class={cn('rounded-lg border border-muted bg-surface p-4 shadow-sm lg:p-6', className)}>
	{@render children()}
</div>
