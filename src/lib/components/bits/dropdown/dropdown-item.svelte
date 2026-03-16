<script lang="ts">
	import { DropdownMenu } from 'bits-ui';
	import type { Snippet } from 'svelte';
	import { cn } from '$lib/utils/common';

	interface Props {
		children: Snippet;
		class?: string;
		disabled?: boolean;
		destructive?: boolean;
		onSelect?: () => void;
		closeOnSelect?: boolean;
	}

	let {
		children,
		class: className = '',
		disabled = false,
		destructive = false,
		onSelect,
		closeOnSelect = true
	}: Props = $props();
</script>

<DropdownMenu.Item
	{disabled}
	{onSelect}
	{closeOnSelect}
	class={cn(
		'relative flex h-9 cursor-pointer items-center rounded-md px-2.5 text-sm font-medium transition-colors outline-none select-none',
		'data-disabled:pointer-events-none data-disabled:opacity-50 data-highlighted:bg-muted',
		destructive ? 'text-destructive data-highlighted:bg-destructive/10' : 'text-foreground',
		className
	)}
>
	{@render children()}
</DropdownMenu.Item>
