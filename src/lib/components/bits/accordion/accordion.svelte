<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Accordion } from 'bits-ui';
	import { ChevronDown } from '@lucide/svelte';
	import { slide } from 'svelte/transition';

	interface AccordionItem {
		value: string;
		title: string;
		content: string;
		disabled?: boolean;
	}

	interface Props {
		items: AccordionItem[];
		type?: 'single' | 'multiple';
		value?: string | string[];
		class?: string;
	}

	let { items, type = 'single', value = $bindable(), class: className = '' }: Props = $props();
</script>

<Accordion.Root
	{type}
	bind:value
	class={cn('w-full divide-y divide-neutral', className)}
	{...{ type } as any}
>
	{#each items as item (item.value)}
		<Accordion.Item value={item.value} disabled={item.disabled} class="group">
			<Accordion.Header>
				<Accordion.Trigger
					class={cn(
						'flex w-full items-center justify-between py-3.5 text-left text-sm font-medium transition-colors',
						'cursor-pointer hover:text-primary disabled:cursor-not-allowed disabled:opacity-50',
						'[&[data-state=open]>svg]:rotate-180'
					)}
				>
					{item.title}
					<ChevronDown class="size-4 shrink-0 transition-transform duration-200" />
				</Accordion.Trigger>
			</Accordion.Header>
			<Accordion.Content forceMount>
				{#snippet child({ open })}
					{#if open}
						<div transition:slide={{ duration: 200 }} class="pb-4 text-sm text-ink/80">
							{item.content}
						</div>
					{/if}
				{/snippet}
			</Accordion.Content>
		</Accordion.Item>
	{/each}
</Accordion.Root>
