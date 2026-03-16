<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	let { children, class: className = '' }: { children: Snippet; class?: string } = $props();
</script>

<div class="mt-auto">
	<div class="border-t border-neutral"></div>
	<div class={cn('flex items-center justify-end gap-2 px-6 py-2.5', className)}>
		{@render children()}
	</div>
</div>
