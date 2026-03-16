<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	type Placement = 'top' | 'bottom' | 'left' | 'right';
	type Color =
		| 'neutral'
		| 'primary'
		| 'secondary'
		| 'accent'
		| 'info'
		| 'success'
		| 'warning'
		| 'error';

	type TooltipProps = {
		content: string;
		placement?: Placement;
		color?: Color;
		open?: boolean;
		class?: string;
		children: Snippet;
	};

	let {
		content,
		placement = 'top',
		color,
		open = false,
		class: className = '',
		children
	}: TooltipProps = $props();
</script>

<div
	class={cn(
		'tooltip',
		`tooltip-${placement}`,
		color && `tooltip-${color}`,
		open && 'tooltip-open',
		className
	)}
	data-tip={content}
>
	{@render children()}
</div>
