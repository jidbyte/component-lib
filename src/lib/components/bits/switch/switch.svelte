<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Label, Switch, useId } from 'bits-ui';

	interface Props {
		checked?: boolean;
		label?: string;
		description?: string;
		disabled?: boolean;
		required?: boolean;
		name?: string;
		value?: string;
		labelPosition?: 'left' | 'right';
		class?: string;
		onCheckedChange?: (checked: boolean) => void;
	}

	let {
		checked = $bindable(false),
		label,
		description,
		disabled = false,
		required = false,
		name,
		value,
		labelPosition = 'right',
		class: className = '',
		onCheckedChange
	}: Props = $props();

	const id = useId();
</script>

<div
	class={cn(
		'flex items-start gap-3',
		labelPosition === 'left' && 'flex-row-reverse justify-end',
		className
	)}
>
	<Switch.Root
		{id}
		bind:checked
		{disabled}
		{required}
		{name}
		{value}
		{onCheckedChange}
		class={cn(
			'group relative inline-flex h-6 w-12 shrink-0 cursor-pointer items-center rounded-full border border-muted transition-colors',
			'data-[state=checked]:bg-active data-[state=unchecked]:bg-neutral',
			'disabled:cursor-not-allowed disabled:opacity-50'
		)}
	>
		<Switch.Thumb
			class={cn(
				'pointer-events-none block size-4.5 rounded-full bg-gray-50 shadow-lg ring-0 transition-transform',
				'data-[state=checked]:translate-x-6.5 data-[state=unchecked]:translate-x-0.5'
			)}
		/>
	</Switch.Root>

	{#if label || description}
		<div class="flex flex-col gap-0.5" class:mt-0.5={!!description}>
			{#if label}
				<Label.Root
					for={id}
					class={cn(
						'cursor-pointer text-sm font-medium select-none',
						disabled && 'cursor-not-allowed opacity-50'
					)}
				>
					{label}
					{#if required}<span class="ml-0.5 text-red-500" aria-hidden="true">*</span>{/if}
				</Label.Root>
			{/if}
			{#if description}
				<p class={cn('text-xs text-tone', disabled && 'opacity-50')}>
					{description}
				</p>
			{/if}
		</div>
	{/if}
</div>
