<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	interface Props {
		class?: string;
		children: Snippet;
	}

	let { class: className = '', children }: Props = $props();
</script>

<h2
	class={cn(
		'inline-flex items-center justify-center gap-2 text-xl font-semibold lg:text-2xl',
		className
	)}
>
	{@render children()}
</h2>
