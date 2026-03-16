<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	interface Props {
		class?: string;
		children: Snippet;
	}

	let { class: className = '', children }: Props = $props();
</script>

<div
	class={cn(
		' flex flex-col items-center justify-between gap-2.5 rounded-lg border border-muted bg-surface p-4 shadow-sm lg:flex-row lg:p-6',
		className
	)}
>
	{@render children()}
</div>
