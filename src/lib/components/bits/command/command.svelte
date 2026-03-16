<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Command } from 'bits-ui';
	import { Search } from '@lucide/svelte';
	import type { Snippet } from 'svelte';

	interface Props {
		children: Snippet;
		placeholder?: string;
		emptyText?: string;
		loading?: boolean;
		class?: string;
	}

	let {
		children,
		placeholder = 'Search...',
		emptyText = 'No results found.',
		loading = false,
		class: className = ''
	}: Props = $props();
</script>

<Command.Root
	loop
	class={cn(
		'flex h-full w-full max-w-lg flex-col overflow-hidden rounded-lg border border-neutral bg-surface text-ink',
		className
	)}
>
	<div class="flex items-center border-b border-neutral p-1">
		<Search class="size-4 w-10 shrink-0 text-tone" />
		<Command.Input
			{placeholder}
			class="h-10 w-full rounded-md bg-muted px-2.5 text-sm font-medium outline-none placeholder:text-neutral focus:ring-1 focus:ring-neutral"
		/>
	</div>

	<Command.List class="max-h-72 overflow-x-hidden overflow-y-auto p-2">
		<Command.Viewport>
			{#if loading}
				<Command.Loading>
					<div class="flex items-center justify-center py-6 text-sm text-tone">Loading...</div>
				</Command.Loading>
			{/if}

			<Command.Empty class="py-6 text-center text-sm text-tone">
				{emptyText}
			</Command.Empty>

			{@render children()}
		</Command.Viewport>
	</Command.List>
</Command.Root>
