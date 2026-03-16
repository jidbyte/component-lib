<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Tabs } from 'bits-ui';
	import type { Component, Snippet } from 'svelte';

	interface TabItem {
		value: string;
		label: string;
		icon?: Component;
		disabled?: boolean;
		content: Snippet;
	}

	type Variant = 'pill' | 'underline' | 'outline';
	type Orientation = 'horizontal' | 'vertical';

	interface Props {
		tabs: TabItem[];
		value?: string;
		variant?: Variant;
		orientation?: Orientation;
		activationMode?: 'automatic' | 'manual';
		loop?: boolean;
		disabled?: boolean;
		class?: string;
		listClass?: string;
		onValueChange?: (value: string) => void;
	}

	let {
		tabs,
		value = $bindable(tabs[0]?.value ?? ''),
		variant = 'pill',
		orientation = 'horizontal',
		activationMode = 'automatic',
		loop = true,
		disabled = false,
		class: className = '',
		listClass = '',
		onValueChange
	}: Props = $props();

	const listVariants: Record<Variant, string> = {
		pill: 'rounded-lg bg-neutral/20 p-1.5',
		underline: 'border-b border-neutral-200 dark:border-neutral-700',
		outline: 'gap-1'
	};

	const triggerVariants: Record<Variant, string> = {
		pill: [
			'rounded-md px-3 py-1.5 text-sm font-medium text-tone hover:text-ink transition-all',
			'data-[state=active]:bg-white/80 data-[state=active]:text-black/80 data-[state=active]:shadow-sm'
		].join(' '),
		underline: [
			'-mb-px border-b-2 border-transparent px-1 py-2 mr-2 text-sm font-medium text-tone hover:text-ink transition-colors',
			'data-[state=active]:border-primary data-[state=active]:text-primary'
		].join(' '),
		outline: [
			'rounded-md border border-transparent px-3 py-1.5 text-sm font-medium text-tone hover:text-ink transition-all',
			'data-[state=active]:bg-none data-[state=active]:border-primary data-[state=active]:hover:bg-muted data-[state=active]:text-primary data-[state=active]:shadow-sm'
		].join(' ')
	};
</script>

<Tabs.Root
	bind:value
	{orientation}
	{activationMode}
	{loop}
	{disabled}
	{onValueChange}
	class={cn('flex', orientation === 'vertical' ? 'flex-row gap-4' : 'flex-col gap-2', className)}
>
	<Tabs.List
		class={cn(
			'flex shrink-0 gap-1',
			orientation === 'vertical' ? 'flex-col' : 'flex-row items-center',
			listVariants[variant],
			listClass
		)}
	>
		{#each tabs as tab (tab.value)}
			<Tabs.Trigger
				value={tab.value}
				disabled={tab.disabled}
				class={cn(
					'inline-flex cursor-pointer items-center gap-1.5 outline-none',
					'disabled:cursor-not-allowed disabled:opacity-40',
					triggerVariants[variant]
				)}
			>
				{#if tab.icon}
					<tab.icon class="size-4 shrink-0" />
				{/if}
				{tab.label}
			</Tabs.Trigger>
		{/each}
	</Tabs.List>

	{#each tabs as tab (tab.value)}
		<Tabs.Content
			value={tab.value}
			class="flex-1 outline-none focus-visible:ring-1 focus-visible:ring-primary focus-visible:ring-offset-2"
		>
			{@render tab.content()}
		</Tabs.Content>
	{/each}
</Tabs.Root>
