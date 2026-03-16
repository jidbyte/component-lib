<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	interface Props {
		class?: string;
		blank?: boolean;
		children: Snippet;
	}

	let { class: className = '', blank = false, children }: Props = $props();
</script>

<div
	class={blank
		? undefined
		: cn('rounded-lg border border-muted bg-surface p-4 shadow-sm lg:p-6', className)}
>
	{@render children()}
</div>
