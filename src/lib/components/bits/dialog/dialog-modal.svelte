<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Dialog } from 'bits-ui';
	import { getContext } from 'svelte';
	import { fade, scale } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import { CircleX } from '@lucide/svelte';
	import type { Snippet } from 'svelte';

	type Size = 'sm' | 'md' | 'lg' | 'xl' | 'full';

	type DialogCtx = {
		size: Size;
		closeOnOutside: boolean;
		showClose: boolean;
	};

	const ctx = getContext<DialogCtx>('dialog');

	type Props = { children?: Snippet };
	let { children }: Props = $props();

	const sizeMap: Record<Size, string> = {
		sm: 'max-w-sm',
		md: 'max-w-lg',
		lg: 'max-w-2xl',
		xl: 'max-w-4xl',
		full: 'max-w-[calc(100vw-2rem)] lg:max-w-[calc(100vw-10rem)]'
	};
</script>

<Dialog.Portal>
	<!-- Overlay -->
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

	<!-- Content shell -->
	<Dialog.Content forceMount interactOutsideBehavior={ctx.closeOnOutside ? 'close' : 'ignore'}>
		{#snippet child({ props, open })}
			{#if open}
				<div
					{...props}
					class={cn(
						'fixed top-1/2 left-1/2 z-51 w-[calc(100%-2rem)] -translate-x-1/2 -translate-y-1/2',
						'overflow-hidden rounded-xl border border-neutral bg-surface shadow-md outline-none dark:bg-muted',
						sizeMap[ctx.size]
					)}
					transition:scale={{ duration: 200, start: 0.95, easing: cubicOut }}
				>
					<!-- X close button -->
					{#if ctx.showClose}
						<Dialog.Close
							class=" absolute top-4 right-4 z-10 inline-flex size-5.5 cursor-pointer items-center justify-center text-tone transition-colors hover:text-red-500"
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
