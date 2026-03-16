<!-- AppSeparator.svelte -->
<script lang="ts">
	import { Separator } from 'bits-ui';
	import { cn } from '$lib/utils/common';

	interface Props {
		orientation?: 'horizontal' | 'vertical';
		decorative?: boolean;
		label?: string;
		class?: string;
	}

	let {
		orientation = 'horizontal',
		decorative = true,
		label,
		class: className = ''
	}: Props = $props();
</script>

{#if label && orientation === 'horizontal'}
	<div class={cn('flex items-center gap-3', className)}>
		<Separator.Root {orientation} {decorative} class="h-px flex-1 bg-neutral" />
		<span class="shrink-0 text-sm text-tone">{label}</span>
		<Separator.Root {orientation} {decorative} class="h-px flex-1 bg-neutral" />
	</div>
{:else}
	<Separator.Root
		{orientation}
		{decorative}
		class={cn(
			'shrink-0 bg-neutral',
			orientation === 'horizontal' ? 'h-px w-full' : 'h-full w-px',
			className
		)}
	/>
{/if}
