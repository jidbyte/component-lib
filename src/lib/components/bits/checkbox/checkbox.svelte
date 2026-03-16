<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Checkbox, Label, useId } from 'bits-ui';
	import { Check, Minus } from '@lucide/svelte';

	interface Props {
		checked?: boolean;
		indeterminate?: boolean;
		label?: string;
		description?: string;
		disabled?: boolean;
		required?: boolean;
		name?: string;
		value?: string;
		id?: string;
		class?: string;
		onCheckedChange?: (checked: boolean) => void;
	}

	let {
		checked = $bindable(false),
		indeterminate = $bindable(false),
		label,
		description,
		disabled = false,
		required = false,
		name,
		value,
		id = useId(),
		class: className = '',
		onCheckedChange
	}: Props = $props();
</script>

<div class={cn('flex items-start gap-3', className)}>
	<Checkbox.Root
		{id}
		bind:checked
		bind:indeterminate
		{disabled}
		{required}
		{name}
		{value}
		{onCheckedChange}
		class={cn(
			'mt-0.5 inline-flex size-4.5 shrink-0 items-center justify-center rounded-md border transition-all duration-150',
			'data-[state=unchecked]:border-tone data-[state=unchecked]:bg-muted/80 data-[state=unchecked]:hover:border-ink',
			'data-[state=checked]:border-accent/50 data-[state=checked]:bg-focus',
			'active:scale-95 disabled:cursor-not-allowed disabled:opacity-50'
		)}
	>
		{#snippet children({ checked: isChecked, indeterminate: isIndeterminate })}
			<span class="text-surface">
				{#if isIndeterminate}
					<Minus class="size-3 stroke-3" />
				{:else if isChecked}
					<Check class="size-3 stroke-3" />
				{/if}
			</span>
		{/snippet}
	</Checkbox.Root>

	{#if label || description}
		<div class="gap-0.2 flex flex-col">
			{#if label}
				<Label.Root
					for={id}
					class={cn('text-sm font-medium', disabled && 'cursor-not-allowed opacity-50')}
				>
					{label}
					{#if required}
						<span class="ml-0.5 text-red-600 dark:text-red-400">*</span>
					{/if}
				</Label.Root>
			{/if}
			{#if description}
				<p class={cn('text-sm text-tone', disabled && 'opacity-50')}>
					{description}
				</p>
			{/if}
		</div>
	{/if}
</div>
