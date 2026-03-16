<script lang="ts">
	import { Command } from 'bits-ui';
	import type { Snippet } from 'svelte';

	interface Props {
		children: Snippet;
		heading?: string;
		separator?: boolean;
	}

	let { children, heading, separator = false }: Props = $props();
</script>

{#if separator}
	<Command.Separator class="my-1 h-px bg-neutral" />
{/if}

<Command.Group>
	{#if heading}
		<Command.GroupHeading class="px-2 py-1.5 text-xs font-medium text-tone">
			{heading}
		</Command.GroupHeading>
	{/if}
	<Command.GroupItems>
		{@render children()}
	</Command.GroupItems>
</Command.Group>
