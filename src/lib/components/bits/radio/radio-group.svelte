<script lang="ts">
	import { RadioGroup, Label, useId } from 'bits-ui';
	import { cn } from '$lib/utils/common';

	interface RadioItem {
		value: string;
		label: string;
		description?: string;
		disabled?: boolean;
	}

	interface Props {
		items: RadioItem[];
		value?: string;
		name?: string;
		orientation?: 'vertical' | 'horizontal';
		disabled?: boolean;
		readonly?: boolean;
		required?: boolean;
		loop?: boolean;
		class?: string;
		onValueChange?: (value: string) => void;
	}

	let {
		items,
		value = $bindable(''),
		name,
		orientation = 'vertical',
		disabled = false,
		readonly = false,
		required = false,
		loop = false,
		class: className = '',
		onValueChange
	}: Props = $props();
</script>

<RadioGroup.Root
	bind:value
	{name}
	{orientation}
	{disabled}
	{readonly}
	{required}
	{loop}
	{onValueChange}
	class={cn(
		'flex',
		orientation === 'vertical' ? 'flex-col gap-4' : 'flex-row flex-wrap gap-8',
		(disabled || readonly) && 'opacity-60',
		className
	)}
>
	{#each items as item (item.value)}
		{@const id = useId()}
		<div class="flex items-start gap-2">
			<RadioGroup.Item
				{id}
				value={item.value}
				disabled={item.disabled}
				class={cn(
					'mt-0.5 size-4 shrink-0 rounded-full border-2 border-tone bg-muted/50 transition-all duration-100',
					'hover:border-accent data-[state=checked]:border-[6px] data-[state=checked]:border-focus',
					'data-disabled:pointer-events-none data-disabled:opacity-50 data-readonly:pointer-events-none',
					'focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2 focus-visible:outline-none'
				)}
			/>
			<div class="flex flex-col gap-0.5">
				<Label.Root
					for={id}
					class={cn(
						'cursor-pointer text-sm font-medium text-ink',
						item.disabled && 'cursor-not-allowed opacity-50'
					)}
				>
					{item.label}
				</Label.Root>
				{#if item.description}
					<p class="text-xs text-tone">
						{item.description}
					</p>
				{/if}
			</div>
		</div>
	{/each}
</RadioGroup.Root>
