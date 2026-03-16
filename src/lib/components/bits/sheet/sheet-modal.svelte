<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Dialog } from 'bits-ui';
	import { getContext } from 'svelte';
	import { fade, fly } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import { CircleX } from '@lucide/svelte';
	import type { Snippet } from 'svelte';

	type Side = 'top' | 'bottom' | 'left' | 'right';
	type SheetCtx = { side: Side; closeOnOutside: boolean; showClose: boolean };

	const ctx = getContext<SheetCtx>('sheet');
	let { children }: { children?: Snippet } = $props();

	const baseClass =
		'fixed z-51 bg-surface dark:bg-muted border-neutral/20 shadow-md outline-none overflow-y-auto';

	const sizeClass: Record<Side, string> = {
		right: 'inset-y-0 right-0 h-full w-full max-w-sm border-l',
		left: 'inset-y-0 left-0 h-full w-full max-w-sm border-r',
		top: 'inset-x-0 top-0 w-full max-h-[50vh] border-b',
		bottom: 'inset-x-0 bottom-0 w-full max-h-[50vh] border-t'
	};

	const flyParams: Record<Side, { x?: number; y?: number }> = {
		right: { x: 320 },
		left: { x: -320 },
		top: { y: -320 },
		bottom: { y: 320 }
	};

	const closeClass: Record<Side, string> = {
		right: 'top-4 right-4',
		left: 'top-4 right-4',
		top: 'bottom-4 right-4',
		bottom: 'top-4 right-4'
	};
</script>

<Dialog.Portal>
	<Dialog.Overlay forceMount>
		{#snippet child({ props, open })}
			{#if open}
				<div
					{...props}
					class="fixed inset-0 z-50 bg-black/20 backdrop-blur-xs"
					transition:fade={{ duration: 180 }}
				></div>
			{/if}
		{/snippet}
	</Dialog.Overlay>

	<Dialog.Content forceMount interactOutsideBehavior={ctx.closeOnOutside ? 'close' : 'ignore'}>
		{#snippet child({ props, open })}
			{#if open}
				<div
					{...props}
					class={cn(baseClass, sizeClass[ctx.side], 'flex flex-col')}
					transition:fly={{ ...flyParams[ctx.side], duration: 220, easing: cubicOut }}
				>
					{#if ctx.showClose}
						<Dialog.Close
							class={cn(
								'absolute z-10 inline-flex size-5.5 cursor-pointer items-center justify-center text-tone transition-colors hover:text-red-500',
								closeClass[ctx.side]
							)}
							aria-label="Close"
						>
							<CircleX />
						</Dialog.Close>
					{/if}

					{@render children?.()}
				</div>
			{/if}
		{/snippet}
	</Dialog.Content>
</Dialog.Portal>
