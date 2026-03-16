<!-- AppSelect.svelte -->
<script lang="ts">
	import { Select } from 'bits-ui';
	import { cn } from '$lib/utils/common';
	import { Check, ChevronsUpDown, ChevronUp, ChevronDown } from '@lucide/svelte';

	interface SelectItem {
		value: string;
		label: string;
		disabled?: boolean;
	}

	interface SelectGroup {
		heading?: string;
		items: SelectItem[];
	}

	type SelectData = SelectItem[] | SelectGroup[];

	function isGrouped(data: SelectData): data is SelectGroup[] {
		return data.length > 0 && 'items' in data[0];
	}

	// Single select props
	interface SingleProps {
		type?: 'single';
		value?: string;
		onValueChange?: (value: string) => void;
	}

	// Multiple select props
	interface MultipleProps {
		type: 'multiple';
		value?: string[];
		onValueChange?: (value: string[]) => void;
	}

	type Props = (SingleProps | MultipleProps) & {
		data: SelectData;
		placeholder?: string;
		label?: string;
		name?: string;
		disabled?: boolean;
		required?: boolean;
		allowDeselect?: boolean;
		loop?: boolean;
		class?: string;
	};

	let {
		type = 'single',
		value = $bindable(),
		data,
		placeholder = 'Select an option...',
		label,
		name,
		disabled = false,
		required = false,
		allowDeselect = false,
		loop = false,
		class: className = '',
		onValueChange
	}: Props = $props();

	// Flatten all items for label lookup
	const allItems = $derived(
		isGrouped(data) ? data.flatMap((g) => g.items) : (data as SelectItem[])
	);

	const triggerLabel = $derived(() => {
		if (!value || (Array.isArray(value) && value.length === 0)) return placeholder;
		if (Array.isArray(value)) {
			const labels = value.map((v) => allItems.find((i) => i.value === v)?.label).filter(Boolean);
			return labels.length > 2
				? `${labels.slice(0, 2).join(', ')} +${labels.length - 2}`
				: labels.join(', ');
		}
		return allItems.find((i) => i.value === value)?.label ?? placeholder;
	});

	const hasValue = $derived(value && (!Array.isArray(value) || value.length > 0));

	const itemClass =
		'flex h-8 w-full cursor-pointer select-none items-center gap-2 rounded-sm px-3 text-sm outline-none data-highlighted:font-medium data-highlighted:bg-secondary/40 data-disabled:pointer-events-none data-disabled:opacity-50';
</script>

<div class={cn('flex w-full flex-col gap-1.5', className)}>
	{#if label}
		<span class="block text-sm font-medium">
			{label}
			{#if required}<span class="ml-0.5 text-red-500">*</span>{/if}
		</span>
	{/if}

	<Select.Root
		{...(({ type, value, onValueChange, name, disabled, required, allowDeselect, loop }) => ({
			type,
			value,
			onValueChange,
			name,
			disabled,
			required,
			allowDeselect,
			loop,
			items: allItems
		}))({ type, value, onValueChange, name, disabled, required, allowDeselect, loop }) as any}
		bind:value={value as never}
	>
		<Select.Trigger
			class={cn(
				'flex h-10 w-full items-center justify-between gap-2 rounded-md px-3 text-sm transition-colors',
				'border border-ink bg-surface hover:border-tone hover:bg-muted/50',
				'focus-visible:ring-1 focus-visible:ring-primary focus-visible:outline-none',
				'data-[state=open]:border-primary data-[state=open]:ring-1 data-[state=open]:ring-primary',
				'data-disabled:cursor-not-allowed data-disabled:opacity-50'
			)}
		>
			<span class={cn('truncate', !hasValue && 'text-neutral')}>
				{triggerLabel()}
			</span>
			<ChevronsUpDown class="size-4 shrink-0 text-ink" />
		</Select.Trigger>

		<Select.Portal>
			<Select.Content
				sideOffset={6}
				class={cn(
					'z-50 max-w-(--bits-select-anchor-width) min-w-(--bits-select-anchor-width) overflow-y-auto rounded-lg border border-neutral bg-surface shadow-sm outline-none dark:bg-muted',
					'data-[state=open]:animate-in data-[state=closed]:animate-out',
					'data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0',
					'data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95',
					'data-[side=bottom]:slide-in-from-top-2 data-[side=top]:slide-in-from-bottom-2'
				)}
			>
				<Select.ScrollUpButton
					class="flex w-full items-center justify-center py-2 text-ink hover:text-neutral"
				>
					<ChevronUp class="size-4" />
				</Select.ScrollUpButton>

				<Select.Viewport class="max-h-64 p-1">
					{#if isGrouped(data)}
						{#each data as group, gi (gi)}
							<Select.Group>
								{#if group.heading}
									<Select.GroupHeading
										class="px-3 pt-2 pb-1 text-xs font-medium tracking-wider text-ink/50"
									>
										{group.heading}
									</Select.GroupHeading>
								{/if}
								{#each group.items as item (item.value)}
									<Select.Item
										value={item.value}
										label={item.label}
										disabled={item.disabled}
										class={itemClass}
									>
										{#snippet children({ selected })}
											{item.label}
											{#if selected}
												<Check class="ml-auto size-4 text-primary" />
											{/if}
										{/snippet}
									</Select.Item>
								{/each}
							</Select.Group>
							{#if gi < data.length - 1}
								<div class="my-1 h-px bg-neutral"></div>
							{/if}
						{/each}
					{:else}
						{#each data as item (item.value)}
							<Select.Item
								value={item.value}
								label={item.label}
								disabled={(item as SelectItem).disabled}
								class={itemClass}
							>
								{#snippet children({ selected })}
									{item.label}
									{#if selected}
										<Check class="ml-auto size-4 text-ink" />
									{/if}
								{/snippet}
							</Select.Item>
						{/each}
					{/if}
				</Select.Viewport>

				<Select.ScrollDownButton
					class="flex w-full items-center justify-center py-2 text-ink hover:text-neutral"
				>
					<ChevronDown class="size-4" />
				</Select.ScrollDownButton>
			</Select.Content>
		</Select.Portal>
	</Select.Root>
</div>
