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
	}

	let { children, class: className = '', sideOffset = 8 }: Props = $props();
</script>

<DropdownMenu.Portal>
	<DropdownMenu.SubContent {sideOffset} forceMount>
		{#snippet child({ wrapperProps, props, open })}
			{#if open}
				<div {...wrapperProps}>
					<div
						{...props}
						class={cn(
							'border-border bg-background z-50 min-w-32 overflow-hidden rounded-lg border p-1 shadow-sm',
							className
						)}
						transition:fly={{ duration: 150, x: -4, easing: cubicOut }}
					>
						{@render children?.()}
					</div>
				</div>
			{/if}
		{/snippet}
	</DropdownMenu.SubContent>
</DropdownMenu.Portal>
