<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Command } from 'bits-ui';
	import type { Snippet, Component } from 'svelte';

	interface Props {
		children: Snippet;
		value: string;
		icon?: Component;
		keywords?: string[];
		disabled?: boolean;
		href?: string;
		onSelect?: () => void;
		class?: string;
	}

	let {
		children,
		value,
		icon: Icon,
		keywords,
		disabled = false,
		href,
		onSelect,
		class: className = ''
	}: Props = $props();

	const baseClass =
		'flex h-8 w-full cursor-pointer items-center gap-2 rounded-md px-2 text-sm outline-none data-selected:font-medium data-selected:bg-secondary/40 data-disabled:pointer-events-none data-disabled:opacity-50';
</script>

{#if href}
	<Command.LinkItem
		{value}
		{href}
		{keywords}
		{disabled}
		{onSelect}
		class={cn(baseClass, className)}
	>
		{#if Icon}<Icon class="size-4 shrink-0 text-ink" />{/if}
		{@render children()}
	</Command.LinkItem>
{:else}
	<Command.Item {value} {keywords} {disabled} {onSelect} class={cn(baseClass, className)}>
		{#if Icon}<Icon class="size-4 shrink-0 text-ink" />{/if}
		{@render children()}
	</Command.Item>
{/if}
