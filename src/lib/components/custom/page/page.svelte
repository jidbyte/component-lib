<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	interface Props {
		class?: string;
		children: Snippet;
	}

	let { class: className = '', children }: Props = $props();
</script>

<div class={cn('contents space-y-4', className)}>
	{@render children()}
</div>
