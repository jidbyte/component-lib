<script lang="ts">
	import { Dialog } from 'bits-ui';
	import { setContext } from 'svelte';
	import type { Snippet } from 'svelte';

	type Side = 'top' | 'bottom' | 'left' | 'right';

	type Props = {
		open?: boolean;
		side?: Side;
		closeOnOutside?: boolean;
		showClose?: boolean;
		children?: Snippet;
	};

	let {
		open = $bindable(false),
		side = 'right',
		closeOnOutside = true,
		showClose = true,
		children
	}: Props = $props();

	setContext('sheet', {
		get side() {
			return side;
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
