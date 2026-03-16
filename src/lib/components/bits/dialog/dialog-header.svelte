<script lang="ts">
	import type { Snippet } from 'svelte';
	import { cn } from '$lib/utils/common';

	interface Props {
		children: Snippet;
		class?: string;
	}

	let { children, class: className = '' }: Props = $props();
</script>

<div
	class={cn(
		'flex items-start justify-between gap-4 bg-muted/50 py-4 pr-12 pl-6 dark:bg-surface/50',
		className
	)}
>
	<div class="flex flex-col gap-0.5">
		{@render children()}
	</div>
</div>
