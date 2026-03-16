<script lang="ts">
	import { Popover } from 'bits-ui';
	import type { Snippet } from 'svelte';

	interface Props {
		children: Snippet;
		open?: boolean;
		onOpenChange?: (open: boolean) => void;
	}

	let { children, open = $bindable(false), onOpenChange }: Props = $props();
</script>

<Popover.Root bind:open {onOpenChange}>
	{@render children()}
</Popover.Root>
