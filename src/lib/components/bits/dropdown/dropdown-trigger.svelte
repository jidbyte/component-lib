<script lang="ts">
	import { DropdownMenu } from 'bits-ui';
	import type { Snippet } from 'svelte';

	interface Props {
		children: Snippet;
		disabled?: boolean;
	}

	let { children, disabled = false }: Props = $props();
</script>

<DropdownMenu.Trigger {disabled} class="contents">
	{@render children()}
</DropdownMenu.Trigger>
