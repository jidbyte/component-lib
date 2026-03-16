<script lang="ts">
	import { cn } from '$lib/utils/common';

	type Shape = 'rectangle' | 'circle' | 'text';

	type SkeletonProps = {
		shape?: Shape;
		width?: string;
		height?: string;
		class?: string;
		lines?: number;
	};

	let {
		shape = 'rectangle',
		width = 'w-full',
		height = 'h-4',
		class: className = '',
		lines = 1
	}: SkeletonProps = $props();

	const shapeClasses: Record<Shape, string> = {
		rectangle: 'rounded-md',
		circle: 'rounded-full',
		text: 'rounded'
	};
</script>

{#if shape === 'text' && lines > 1}
	<div class="flex flex-col gap-2">
		{#each Array(lines) as _, i}
			<div
				class={cn(
					'animate-pulse bg-linear-to-r from-muted via-neutral/20 to-neutral/30 bg-size-[200%_100%]',
					shapeClasses[shape],
					height,
					i === lines - 1 ? 'w-3/4' : 'w-full',
					className
				)}
			></div>
		{/each}
	</div>
{:else}
	<div
		class={cn(
			'animate-pulse bg-linear-to-r from-muted via-neutral/20 to-neutral/30 bg-size-[200%_100%]',
			shapeClasses[shape],
			width,
			height,
			className
		)}
	></div>
{/if}
