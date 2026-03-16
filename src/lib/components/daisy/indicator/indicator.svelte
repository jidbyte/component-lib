<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	type Horizontal = 'start' | 'center' | 'end';
	type Vertical = 'top' | 'middle' | 'bottom';

	type IndicatorProps = {
		label: Snippet | string;
		horizontal?: Horizontal;
		vertical?: Vertical;
		labelClass?: string;
		class?: string;
		children: Snippet;
	};

	let {
		label,
		horizontal = 'end',
		vertical = 'top',
		labelClass = '',
		class: className = '',
		children
	}: IndicatorProps = $props();
</script>

<div class={cn('indicator', className)}>
	<span
		class={cn('indicator-item', `indicator-${horizontal}`, `indicator-${vertical}`, labelClass)}
	>
		{#if typeof label === 'string'}
			{label}
		{:else}
			{@render label()}
		{/if}
	</span>
	{@render children()}
</div>
