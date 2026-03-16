<script lang="ts">
	import { cn } from '$lib/utils/common';

	let { class: className = '' }: { class?: string } = $props();
</script>

<div class={cn('border-t border-neutral py-2', className)}></div>
