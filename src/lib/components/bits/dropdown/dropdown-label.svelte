<script lang="ts">
	import type { Snippet } from 'svelte';
	import { cn } from '$lib/utils/common';

	interface Props {
		children: Snippet;
		class?: string;
	}

	let { children, class: className = '' }: Props = $props();
</script>

<div class={cn('px-2.5 py-1.5 text-xs font-semibold text-ink/80', className)}>
	{@render children()}
</div>
