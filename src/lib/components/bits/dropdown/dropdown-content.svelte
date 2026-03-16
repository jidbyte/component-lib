<script lang="ts">
	import { DropdownMenu } from 'bits-ui';
	import { fly } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import type { Snippet } from 'svelte';
	import { cn } from '$lib/utils/common';

	interface Props {
		children?: Snippet;
		class?: string;
		sideOffset?: number;
		align?: 'start' | 'center' | 'end';
	}

	let { children, class: className = '', sideOffset = 6, align = 'center' }: Props = $props();
</script>

<DropdownMenu.Portal>
	<DropdownMenu.Content {sideOffset} {align} forceMount>
		{#snippet child({ wrapperProps, props, open })}
			{#if open}
				<div {...wrapperProps}>
					<div
						{...props}
						class={cn(
							'z-50 min-w-32 overflow-hidden rounded-lg border border-neutral bg-muted p-2 shadow-md',
							className
						)}
						transition:fly={{ duration: 180, y: -4, easing: cubicOut }}
					>
						{@render children?.()}
					</div>
				</div>
			{/if}
		{/snippet}
	</DropdownMenu.Content>
</DropdownMenu.Portal>
