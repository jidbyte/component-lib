<script lang="ts">
	import { Popover } from 'bits-ui';
	import type { Snippet } from 'svelte';

	interface Props {
		children: Snippet;
		openOnHover?: boolean;
		openDelay?: number;
		closeDelay?: number;
		class?: string;
	}

	let {
		children,
		openOnHover = false,
		openDelay = 500,
		closeDelay = 500,
		class: className = ''
	}: Props = $props();
</script>

<Popover.Trigger {openOnHover} {openDelay} {closeDelay} class={className}>
	{#snippet child({ props })}
		<span {...props}>
			{@render children()}
		</span>
	{/snippet}
</Popover.Trigger>
