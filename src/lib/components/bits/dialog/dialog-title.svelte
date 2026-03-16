<script lang="ts">
	import { Dialog } from 'bits-ui';
	import type { Snippet } from 'svelte';
	import { cn } from '$lib/utils/common';

	interface Props {
		children: Snippet;
		class?: string;
		level?: 1 | 2 | 3 | 4 | 5 | 6;
	}

	let { children, class: className = '', level = 3 }: Props = $props();
</script>

<Dialog.Title {level} class={cn('text-lg leading-normal font-semibold text-ink', className)}>
	{@render children()}
</Dialog.Title>
