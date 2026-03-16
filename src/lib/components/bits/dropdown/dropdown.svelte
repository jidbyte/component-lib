<script lang="ts">
	import { DropdownMenu } from 'bits-ui';
	import { setContext } from 'svelte';
	import type { Snippet } from 'svelte';

	interface Props {
		open?: boolean;
		children?: Snippet;
	}

	let { open = $bindable(false), children }: Props = $props();

	setContext('dropdown-menu', {
		get open() {
			return open;
		},
		close() {
			open = false;
		}
	});
</script>

<DropdownMenu.Root bind:open>
	{@render children?.()}
</DropdownMenu.Root>
