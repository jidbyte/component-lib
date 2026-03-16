<script lang="ts">
	import { DropdownMenu } from 'bits-ui';
	import type { Snippet } from 'svelte';

	interface Props {
		children: Snippet;
		open?: boolean;
	}

	let { children, open = $bindable(false) }: Props = $props();
</script>

<DropdownMenu.Sub bind:open>
	{@render children()}
</DropdownMenu.Sub>
