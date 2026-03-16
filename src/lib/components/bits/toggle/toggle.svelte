<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Toggle } from 'bits-ui';
	import type { Component, Snippet } from 'svelte';

	type Variant = 'default' | 'outline' | 'ghost';
	type Size = 'sm' | 'md' | 'lg' | 'icon';

	interface Props {
		pressed?: boolean;
		variant?: Variant;
		size?: Size;
		disabled?: boolean;
		label?: string;
		icon?: Component;
		iconPressed?: Component;
		children?: Snippet;
		class?: string;
		onPressedChange?: (pressed: boolean) => void;
	}

	let {
		pressed = $bindable(false),
		variant = 'default',
		size = 'md',
		disabled = false,
		label,
		icon: Icon,
		iconPressed: IconPressed,
		children,
		class: className = '',
		onPressedChange
	}: Props = $props();

	const base = [
		'inline-flex shrink-0 items-center justify-center gap-2 rounded-md font-medium outline-none transition-all',
		'focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2',
		'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer select-none',
		'active:scale-[0.97]'
	].join(' ');

	const variants: Record<Variant, string> = {
		default: [
			'bg-tone/20 hover:bg-ink/20 text-ink',
			'data-[state=on]:bg-ink data-[state=on]:text-surface data-[state=on]:hover:bg-ink/90'
		].join(' '),
		outline: [
			'bg-none text-ink border border-ink hover:bg-muted',
			'data-[state=on]:bg-primary/10 data-[state=on]:text-primary data-[state=on]:border-primary data-[state=on]:hover:bg-muted/50'
		].join(' '),
		ghost: [
			'bg-muted/50 text-ink hover:bg-neutral/30',
			'data-[state=on]:bg-muted data-[state=on]:text-ink data-[state=on]:hover:bg-neutral/30'
		].join(' ')
	};

	const sizes: Record<Size, string> = {
		sm: 'h-8 px-2.5 text-xs',
		md: 'h-9 px-3 text-sm',
		lg: 'h-10 px-4 text-sm',
		icon: 'size-9'
	};

	const ActiveIcon = $derived(pressed && IconPressed ? IconPressed : Icon);
</script>

<Toggle.Root
	bind:pressed
	{disabled}
	{onPressedChange}
	aria-label={label ?? (size === 'icon' ? 'Toggle' : undefined)}
	class={cn(base, variants[variant], sizes[size], className)}
>
	{#if ActiveIcon}
		<ActiveIcon class={cn('shrink-0', size === 'icon' ? 'size-5' : 'size-4')} />
	{/if}
	{#if children && size !== 'icon'}
		{@render children()}
	{:else if label && size !== 'icon'}
		{label}
	{/if}
</Toggle.Root>
