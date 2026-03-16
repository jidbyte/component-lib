<script lang="ts">
	import { DropdownMenu } from 'bits-ui';
	import type { Snippet } from 'svelte';
	import { cn } from '$lib/utils/common';
	import { ChevronRight } from '@lucide/svelte';

	interface Props {
		children: Snippet;
		class?: string;
		disabled?: boolean;
	}

	let { children, class: className = '', disabled = false }: Props = $props();
</script>

<DropdownMenu.SubTrigger
	{disabled}
	class={cn(
		'flex h-9 cursor-pointer items-center justify-between rounded-md px-2.5 text-sm font-medium text-ink/80 transition-colors outline-none select-none',
		'data-disabled:pointer-events-none data-disabled:opacity-50 data-highlighted:bg-muted data-[state=open]:bg-muted',
		className
	)}
>
	<div class="flex items-center gap-2">
		{@render children()}
	</div>
	<ChevronRight />
</DropdownMenu.SubTrigger>
