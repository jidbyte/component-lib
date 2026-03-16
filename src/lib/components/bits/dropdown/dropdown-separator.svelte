<script lang="ts">
	import { DropdownMenu } from 'bits-ui';
	import { cn } from '$lib/utils/common';

	interface Props {
		class?: string;
	}

	let { class: className = '' }: Props = $props();
</script>

<DropdownMenu.Separator class={cn('bg-border -mx-1 my-1 h-px', className)} />
