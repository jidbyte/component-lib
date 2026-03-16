<!-- PopoverContent.svelte -->
<script lang="ts">
	import { Popover } from 'bits-ui';
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	interface Props {
		children: Snippet;
		side?: 'top' | 'bottom' | 'left' | 'right';
		align?: 'start' | 'center' | 'end';
		sideOffset?: number;
		alignOffset?: number;
		trapFocus?: boolean;
		class?: string;
	}

	let {
		children,
		side = 'bottom',
		align = 'start',
		sideOffset = 6,
		alignOffset = 0,
		trapFocus = false,
		class: className = ''
	}: Props = $props();
</script>

<Popover.Portal>
	<Popover.Content
		{side}
		{align}
		{sideOffset}
		{alignOffset}
		{trapFocus}
		class={cn(
			'z-50 w-full min-w-40 rounded-md border border-neutral bg-surface p-4 text-wrap shadow-md outline-none dark:bg-muted',
			'data-[state=open]:animate-in data-[state=closed]:animate-out',
			'data-[state=closed]:fade-out-95 data-[state=open]:fade-in-95',
			'data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95',
			'data-[side=bottom]:slide-in-from-top-2 data-[side=top]:slide-in-from-bottom-2',
			'data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2',
			'origin-(--bits-popover-content-transform-origin)',
			className
		)}
	>
		{@render children()}
	</Popover.Content>
</Popover.Portal>
