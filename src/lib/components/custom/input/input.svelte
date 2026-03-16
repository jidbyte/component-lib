<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { HTMLInputAttributes } from 'svelte/elements';
	import type { Component } from 'svelte';

	type InputProps = HTMLInputAttributes & {
		ref?: HTMLInputElement | null;
		icon?: Component;
		iconClass?: string;
	};

	let {
		ref = $bindable(null),
		value = $bindable(),
		type = 'text',
		class: className = '',
		icon: IconComponent,
		iconClass = '',
		...rest
	}: InputProps = $props();

	let hasIcon = $derived(!!IconComponent);
	let paddingClass = $derived(hasIcon ? 'pl-8' : '');
</script>

<div class="relative">
	{#if hasIcon && IconComponent}
		<div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-2.5">
			<IconComponent class={cn('mt-0.5 size-4 text-ink/80', iconClass)} />
		</div>
	{/if}

	<input
		bind:this={ref}
		bind:value
		{type}
		class={cn(
			'flex h-10 w-full rounded-md border border-tone bg-muted/50 p-2 text-sm font-medium tracking-wide text-ink transition-all outline-none lg:min-w-sm',
			'focus-visible:border-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:outline-none',
			'placeholder:text-neutral disabled:cursor-not-allowed disabled:opacity-60 aria-invalid:border-none aria-invalid:ring-1 aria-invalid:ring-red-500',
			paddingClass,
			className
		)}
		{...rest}
	/>
</div>
