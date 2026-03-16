<script lang="ts">
	import { Dialog } from 'bits-ui';
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	let { children, class: className = '' }: { children: Snippet; class?: string } = $props();
</script>

<Dialog.Description class={cn('text-sm leading-tight text-tone', className)}>
	{@render children()}
</Dialog.Description>
