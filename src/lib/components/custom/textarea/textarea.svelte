<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { HTMLTextareaAttributes } from 'svelte/elements';

	type TextareaProps = HTMLTextareaAttributes & {
		ref?: HTMLTextAreaElement | null;
	};

	let {
		ref = $bindable(null),
		value = $bindable(),
		class: className = '',
		...rest
	}: TextareaProps = $props();
</script>

<textarea
	bind:this={ref}
	bind:value
	class={cn(
		'flex w-full resize-none rounded-md border border-tone bg-muted/50 p-2 text-sm font-medium tracking-wide text-ink transition-all outline-none',
		'focus-visible:border-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:outline-none',
		'placeholder:text-neutral disabled:cursor-not-allowed disabled:opacity-60 aria-invalid:border-none aria-invalid:ring-1 aria-invalid:ring-red-500',
		className
	)}
	{...rest}
></textarea>
