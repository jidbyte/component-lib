<script lang="ts">
	import { Dialog } from 'bits-ui';
	import type { Snippet } from 'svelte';
	import { cn } from '$lib/utils/common';

	interface Props {
		children: Snippet;
		class?: string;
	}

	let { children, class: className = '' }: Props = $props();
</script>

<Dialog.Description class={cn('text-sm leading-tight text-tone', className)}>
	{@render children()}
</Dialog.Description>
