<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	let { children, class: className = '' }: { children: Snippet; class?: string } = $props();
</script>

<div class={cn('flex flex-col gap-0.5 rounded-t-lg p-4 pb-0 md:p-6 md:pb-0', className)}>
	{@render children()}
</div>
