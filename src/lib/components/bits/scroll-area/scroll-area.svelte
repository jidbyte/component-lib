<script lang="ts">
	import { ScrollArea } from 'bits-ui';
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	type ScrollType = 'hover' | 'scroll' | 'auto' | 'always';
	type Orientation = 'vertical' | 'horizontal' | 'both';

	interface Props {
		children: Snippet;
		orientation?: Orientation;
		type?: ScrollType;
		scrollHideDelay?: number;
		maxHeight?: string;
		maxWidth?: string;
		class?: string;
		viewportClass?: string;
	}

	let {
		children,
		orientation = 'vertical',
		type = 'hover',
		scrollHideDelay = 600,
		maxHeight,
		maxWidth,
		class: className = '',
		viewportClass = ''
	}: Props = $props();

	const scrollbarBase =
		'touch-none select-none rounded-full transition-all duration-200 data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out-0 data-[state=visible]:fade-in-0';
</script>

<ScrollArea.Root {type} {scrollHideDelay} class={cn('relative overflow-hidden', className)}>
	<ScrollArea.Viewport
		class={cn('h-full w-full', viewportClass)}
		style={[maxHeight && `max-height: ${maxHeight}`, maxWidth && `max-width: ${maxWidth}`]
			.filter(Boolean)
			.join('; ')}
	>
		{@render children()}
	</ScrollArea.Viewport>

	{#if orientation === 'vertical' || orientation === 'both'}
		<ScrollArea.Scrollbar
			orientation="vertical"
			class={cn(
				scrollbarBase,
				'flex w-2 border-l border-l-transparent p-px hover:w-2.5',
				'bg-neutral-100 hover:bg-neutral-200 dark:bg-neutral-800 dark:hover:bg-neutral-700'
			)}
		>
			<ScrollArea.Thumb class="flex-1 rounded-full bg-neutral-400 dark:bg-neutral-500" />
		</ScrollArea.Scrollbar>
	{/if}

	{#if orientation === 'horizontal' || orientation === 'both'}
		<ScrollArea.Scrollbar
			orientation="horizontal"
			class={cn(
				scrollbarBase,
				'flex h-2 border-t border-t-transparent p-px hover:h-2.5',
				'bg-neutral-100 hover:bg-neutral-200 dark:bg-neutral-800 dark:hover:bg-neutral-700'
			)}
		>
			<ScrollArea.Thumb class="rounded-full bg-neutral-400 dark:bg-neutral-500" />
		</ScrollArea.Scrollbar>
	{/if}

	{#if orientation === 'both'}
		<ScrollArea.Corner class="bg-neutral-100 dark:bg-neutral-800" />
	{/if}
</ScrollArea.Root>
