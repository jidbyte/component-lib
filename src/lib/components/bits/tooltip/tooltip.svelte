<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Tooltip } from 'bits-ui';
	import type { Snippet } from 'svelte';

	interface Props {
		children: Snippet;
		content: Snippet | string;
		side?: 'top' | 'bottom' | 'left' | 'right';
		align?: 'start' | 'center' | 'end';
		sideOffset?: number;
		delayDuration?: number;
		skipDelayDuration?: number;
		disabled?: boolean;
		shortcut?: string;
		class?: string;
	}

	let {
		children,
		content,
		side = 'bottom',
		align = 'start',
		sideOffset = 8,
		delayDuration = 400,
		skipDelayDuration = 200,
		disabled = false,
		shortcut,
		class: className = ''
	}: Props = $props();
</script>

<Tooltip.Provider {delayDuration} {skipDelayDuration}>
	<Tooltip.Root {delayDuration} {disabled}>
		<Tooltip.Trigger>
			{#snippet child({ props })}
				<span {...props} class={cn('inline-flex', className)}>
					{@render children()}
				</span>
			{/snippet}
		</Tooltip.Trigger>

		<Tooltip.Portal>
			<Tooltip.Content
				{side}
				{align}
				{sideOffset}
				class={cn(
					'z-50 origin-(--bits-tooltip-content-transform-origin)',
					'animate-in fade-in-0 zoom-in-95',
					'data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=closed]:zoom-out-95',
					'data-[side=bottom]:slide-in-from-top-2 data-[side=top]:slide-in-from-bottom-2',
					'data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2'
				)}
			>
				<div class="flex items-center gap-2 rounded-sm bg-ink px-2 py-1.5 text-surface shadow-md">
					<span class="text-xs font-medium">
						{#if typeof content === 'string'}
							{content}
						{:else}
							{@render content()}
						{/if}
					</span>
					{#if shortcut}
						<kbd class="rounded border px-1.5 py-0.5 font-mono text-[10px]">
							{shortcut}
						</kbd>
					{/if}
				</div>
			</Tooltip.Content>
		</Tooltip.Portal>
	</Tooltip.Root>
</Tooltip.Provider>
