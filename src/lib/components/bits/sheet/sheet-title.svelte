<script lang="ts">
	import { Dialog } from 'bits-ui';
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	let { children, class: className = '' }: { children: Snippet; class?: string } = $props();
</script>

<Dialog.Title class={cn('text-lg leading-normal font-semibold text-ink', className)}>
	{@render children()}
</Dialog.Title>
