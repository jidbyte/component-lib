<script lang="ts">
	import { Dialog } from 'bits-ui';
	import type { Snippet } from 'svelte';

	let { children }: { children: Snippet } = $props();
</script>

<Dialog.Trigger class="contents">
	{@render children()}
</Dialog.Trigger>
