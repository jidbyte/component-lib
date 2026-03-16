<!-- AppProgress.svelte -->
<script lang="ts">
	import { Progress, useId } from 'bits-ui';
	import { cn } from '$lib/utils/common';

	type ProgressColor = 'default' | 'focus' | 'success' | 'warning' | 'destructive';
	type ProgressSize = 'sm' | 'md' | 'lg';

	interface Props {
		value?: number | null;
		max?: number;
		min?: number;
		label?: string;
		showValue?: boolean;
		color?: ProgressColor;
		size?: ProgressSize;
		animated?: boolean;
		class?: string;
	}

	let {
		value = 0,
		max = 100,
		min = 0,
		label,
		showValue = false,
		color = 'default',
		size = 'md',
		animated = true,
		class: className = ''
	}: Props = $props();

	const labelId = useId();

	const percentage = $derived(
		value === null ? null : Math.round(((value - min) / (max - min)) * 100)
	);

	const trackSizes: Record<ProgressSize, string> = {
		sm: 'h-1.5',
		md: 'h-2.5',
		lg: 'h-4'
	};

	const fillColors: Record<ProgressColor, string> = {
		default: 'bg-primary',
		focus: 'bg-focus',
		success: 'bg-emerald-500',
		warning: 'bg-amber-500',
		destructive: 'bg-red-500'
	};
</script>

<div class={cn('flex w-full flex-col gap-1.5 font-medium', className)}>
	{#if label || showValue}
		<div class="flex items-center justify-between">
			{#if label}
				<span id={labelId} class="text-sm text-ink/80">
					{label}
				</span>
			{/if}
			{#if showValue}
				<span class="text-xs">
					{value === null ? '—' : `${percentage}%`}
				</span>
			{/if}
		</div>
	{/if}

	<Progress.Root
		{value}
		{min}
		{max}
		aria-labelledby={label ? labelId : undefined}
		aria-label={!label ? 'Progress' : undefined}
		class={cn('relative w-full overflow-hidden rounded-full bg-neutral/80', trackSizes[size])}
	>
		{#if value === null}
			<!-- Indeterminate -->
			<div
				class={cn(
					'absolute h-full w-1/3 rounded-full',
					fillColors[color],
					'animate-[indeterminate_1.5s_ease-in-out_infinite]'
				)}
			></div>
		{:else}
			<!-- Determinate -->
			<div
				class={cn(
					'h-full rounded-full',
					fillColors[color],
					animated && 'transition-[width] duration-500 ease-in-out'
				)}
				style="width: {percentage}%"
			></div>
		{/if}
	</Progress.Root>
</div>
