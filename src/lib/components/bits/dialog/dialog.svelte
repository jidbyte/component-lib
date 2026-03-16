<script lang="ts">
	import { Dialog } from 'bits-ui';
	import { setContext } from 'svelte';
	import type { Snippet } from 'svelte';

	type Size = 'sm' | 'md' | 'lg' | 'xl' | 'full';

	type Props = {
		open?: boolean;
		size?: Size;
		closeOnOutside?: boolean;
		showClose?: boolean;
		children?: Snippet;
	};

	let {
		open = $bindable(false),
		size = 'md',
		closeOnOutside = true,
		showClose = true,
		children
	}: Props = $props();

	// Share config with descendant panel/sub-components via context
	setContext('dialog', {
		get size() {
			return size;
		},
		get closeOnOutside() {
			return closeOnOutside;
		},
		get showClose() {
			return showClose;
		}
	});
</script>

<Dialog.Root bind:open>
	{@render children?.()}
</Dialog.Root>
