<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	let { children, class: className = '' }: { children: Snippet; class?: string } = $props();
</script>

<div class={cn('flex items-center gap-2 p-4 pt-0 md:p-6 md:pt-0', className)}>
	{@render children()}
</div>
