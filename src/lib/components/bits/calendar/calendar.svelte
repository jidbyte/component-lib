<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Calendar } from 'bits-ui';
	import { ChevronLeft, ChevronRight } from '@lucide/svelte';
	import { getLocalTimeZone, today } from '@internationalized/date';
	import type { DateValue } from '@internationalized/date';

	interface Props {
		value?: DateValue;
		type?: 'single' | 'multiple';
		minValue?: DateValue;
		maxValue?: DateValue;
		isDateDisabled?: (date: DateValue) => boolean;
		isDateUnavailable?: (date: DateValue) => boolean;
		fixedWeeks?: boolean;
		disabled?: boolean;
		class?: string;
		onValueChange?: (value: DateValue | DateValue[]) => void;
	}

	let {
		value = $bindable(today(getLocalTimeZone())),
		type = 'single',
		minValue,
		maxValue,
		isDateDisabled,
		isDateUnavailable,
		fixedWeeks = true,
		disabled = false,
		class: className = '',
		onValueChange
	}: Props = $props();
</script>

<Calendar.Root
	{type}
	bind:value
	{minValue}
	{maxValue}
	{isDateDisabled}
	{isDateUnavailable}
	{fixedWeeks}
	{disabled}
	{onValueChange}
	weekdayFormat="short"
	class={cn('w-fit rounded-xl border border-neutral bg-surface p-4 text-ink shadow-sm', className)}
	{...{ type } as any}
>
	{#snippet children({ months, weekdays })}
		<Calendar.Header class="mb-4 flex items-center justify-between">
			<Calendar.PrevButton
				class="inline-flex size-8 items-center justify-center rounded-full bg-muted hover:bg-tone/20 disabled:opacity-40"
			>
				<ChevronLeft class="size-4.5" />
			</Calendar.PrevButton>
			<Calendar.Heading class="text-sm font-semibold" />
			<Calendar.NextButton
				class="inline-flex size-8 items-center justify-center rounded-full bg-muted hover:bg-tone/20 disabled:opacity-40"
			>
				<ChevronRight class="size-4.5" />
			</Calendar.NextButton>
		</Calendar.Header>

		{#each months as month, i (i)}
			<Calendar.Grid class="w-full border-collapse">
				<Calendar.GridHead>
					<Calendar.GridRow class="mb-1 flex justify-between">
						{#each weekdays as day, i (i)}
							<Calendar.HeadCell class="w-9 text-center text-xs font-medium text-tone">
								{day.slice(0, 2)}
							</Calendar.HeadCell>
						{/each}
					</Calendar.GridRow>
				</Calendar.GridHead>
				<Calendar.GridBody class="space-y-1">
					{#each month.weeks as weekDates, i (i)}
						<Calendar.GridRow class="flex justify-between">
							{#each weekDates as date, i (i)}
								<Calendar.Cell {date} month={month.value} class="relative p-0 text-center">
									<Calendar.Day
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
									</Calendar.Day>
								</Calendar.Cell>
							{/each}
						</Calendar.GridRow>
					{/each}
				</Calendar.GridBody>
			</Calendar.Grid>
		{/each}
	{/snippet}
</Calendar.Root>
