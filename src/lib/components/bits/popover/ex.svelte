<script lang="ts">
	import { Avatar } from '../avatar';
	import { Button } from '../button';
	import PopoverContent from './popover-content.svelte';
	import PopoverTrigger from './popover-trigger.svelte';
	import Popover from './popover.svelte';

	let open = $state(false);
</script>

<!-- Basic info popover -->
<div class="grid place-content-center">
	<Popover>
		<PopoverTrigger>
			<Button variant="outline">More info</Button>
		</PopoverTrigger>
		<PopoverContent side="right" align="center">
			<p class="text-sm">This is some helpful information.</p>
		</PopoverContent>
	</Popover>
</div>

<!-- Hover profile card -->
<Popover>
	<PopoverTrigger openOnHover openDelay={200} closeDelay={100}>
		<Avatar fallback="Hunter Johnston" />
	</PopoverTrigger>
	<PopoverContent side="bottom" align="start" class="w-64">
		<div class="flex items-center gap-3">
			<Avatar fallback="Hunter Johnston" size="lg" />
			<div>
				<p class="text-sm font-semibold">Hunter Johnston</p>
				<p class="text-xs text-neutral-400">@huntabyte</p>
			</div>
		</div>
	</PopoverContent>
</Popover>

<!-- Top aligned -->
<Popover>
	<PopoverTrigger>
		<Button variant="ghost">Open above</Button>
	</PopoverTrigger>
	<PopoverContent side="top">
		<p class="text-sm">Appears above the trigger.</p>
	</PopoverContent>
</Popover>

<Popover bind:open>
	<PopoverTrigger>
		<Button onclick={() => (open = true)}>Open</Button>
	</PopoverTrigger>
	<PopoverContent>
		<Button onclick={() => (open = false)}>Close me</Button>
	</PopoverContent>
</Popover>
