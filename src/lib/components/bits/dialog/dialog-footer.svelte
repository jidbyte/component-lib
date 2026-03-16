<script lang="ts">
	import type { Snippet } from 'svelte';
	import { cn } from '$lib/utils/common';

	interface Props {
		children: Snippet;
		class?: string;
	}

	let { children, class: className = '' }: Props = $props();
</script>

<div class="border-t border-neutral"></div>
<div class={cn('flex items-center justify-end gap-2 px-6 py-2.5', className)}>
	{@render children()}
</div>
