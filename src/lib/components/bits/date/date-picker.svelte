<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { DatePicker } from 'bits-ui';
	import { CalendarIcon, ChevronLeft, ChevronRight } from '@lucide/svelte';
	import type { DateValue } from '@internationalized/date';

	interface Props {
		value?: DateValue;
		label?: string;
		placeholder?: string;
		minValue?: DateValue;
		maxValue?: DateValue;
		isDateDisabled?: (date: DateValue) => boolean;
		isDateUnavailable?: (date: DateValue) => boolean;
		disabled?: boolean;
		readonly?: boolean;
		required?: boolean;
		name?: string;
		class?: string;
		onValueChange?: (value: DateValue | undefined) => void;
	}

	let {
		value = $bindable(),
		label,
		minValue,
		maxValue,
		isDateDisabled,
		isDateUnavailable,
		disabled = false,
		readonly = false,
		required = false,
		name,
		class: className = '',
		onValueChange
	}: Props = $props();
</script>

<DatePicker.Root
	bind:value
	{minValue}
	{maxValue}
	{isDateDisabled}
	{isDateUnavailable}
	{disabled}
	{readonly}
	{required}
	{onValueChange}
	weekdayFormat="short"
	fixedWeeks
	closeOnDateSelect
>
	<div class={cn('flex w-full flex-col gap-1.5', className)}>
		{#if label}
			<DatePicker.Label class="block text-sm font-medium text-ink/80 select-none">
				{label}
				{#if required}<span class="ml-0.5 text-red-500">*</span>{/if}
			</DatePicker.Label>
		{/if}

		<!-- Input -->
		<DatePicker.Input
			{name}
			class={cn(
				'flex h-10 w-full items-center rounded-md bg-muted px-2 text-sm text-ink transition-colors',
				'border border-neutral hover:border-ink data-invalid:border-red-500',
				'disabled:cursor-not-allowed disabled:opacity-50'
			)}
		>
			{#snippet children({ segments })}
				{#each segments as { part, value: segVal }, i (part + i)}
					{#if part === 'literal'}
						<DatePicker.Segment {part} class="px-0.5 text-neutral select-none">
							{segVal}
						</DatePicker.Segment>
					{:else}
						<DatePicker.Segment
							{part}
							class={cn(
								'cursor-pointer rounded-sm px-1 tabular-nums caret-transparent outline-none',
								'hover:bg-tone/20 focus:font-semibold',
								'aria-[valuetext=Empty]:text-neutral'
							)}
						>
							{segVal}
						</DatePicker.Segment>
					{/if}
				{/each}

				<DatePicker.Trigger
					class="ml-auto inline-flex size-7 cursor-pointer items-center justify-center rounded-md text-tone transition-colors hover:bg-tone/20 hover:text-ink"
				>
					<CalendarIcon class="size-4" />
				</DatePicker.Trigger>
			{/snippet}
		</DatePicker.Input>

		<!-- Popover calendar -->
		<DatePicker.Content sideOffset={8} class="z-50">
			<DatePicker.Calendar
				class="rounded-xl border border-neutral bg-surface p-4 text-ink shadow-md "
			>
				{#snippet children({ months, weekdays })}
					<DatePicker.Header class="mb-4 flex items-center justify-between">
						<DatePicker.PrevButton
							class="inline-flex size-8 items-center justify-center rounded-full bg-muted hover:bg-tone/20 disabled:opacity-40"
						>
							<ChevronLeft class="size-4.5" />
						</DatePicker.PrevButton>
						<DatePicker.Heading class="text-sm font-semibold" />
						<DatePicker.NextButton
							class="inline-flex size-8 items-center justify-center rounded-full bg-muted hover:bg-tone/20 disabled:opacity-40"
						>
							<ChevronRight class="size-4.5" />
						</DatePicker.NextButton>
					</DatePicker.Header>

					{#each months as month (month.value)}
						<DatePicker.Grid class="w-full border-collapse">
							<DatePicker.GridHead>
								<DatePicker.GridRow class="mb-1 flex justify-between">
									{#each weekdays as day (day)}
										<DatePicker.HeadCell class="w-9 text-center text-xs font-medium text-tone">
											{day.slice(0, 2)}
										</DatePicker.HeadCell>
									{/each}
								</DatePicker.GridRow>
							</DatePicker.GridHead>
							<DatePicker.GridBody class="space-y-1">
								{#each month.weeks as weekDates (weekDates)}
									<DatePicker.GridRow class="flex justify-between">
										{#each weekDates as date (date)}
											<DatePicker.Cell {date} month={month.value} class="relative p-0 text-center">
												<DatePicker.Day
													class={cn(
														'group inline-flex size-9 cursor-pointer items-center justify-center rounded-md text-sm',
														'border border-transparent bg-transparent transition-colors hover:bg-neutral/20',
														'data-selected:bg-secondary data-selected:font-medium data-selected:hover:bg-secondary/50',
														'data-today:font-medium data-today:underline data-today:underline-offset-2',
														'data-outside-month:pointer-events-none data-outside-month:opacity-50',
														'data-disabled:pointer-events-none data-disabled:opacity-30',
														'data-unavailable:line-through data-unavailable:opacity-50'
													)}
												>
													{date.day}
												</DatePicker.Day>
											</DatePicker.Cell>
										{/each}
									</DatePicker.GridRow>
								{/each}
							</DatePicker.GridBody>
						</DatePicker.Grid>
					{/each}
				{/snippet}
			</DatePicker.Calendar>
		</DatePicker.Content>
	</div>
</DatePicker.Root>
