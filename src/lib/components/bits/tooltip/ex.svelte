<script lang="ts">
	import { Bold, Copy, Italic, Settings, Trash, Underline } from '@lucide/svelte';
	import { Button } from '../button';
	import { Toggle } from '../toggle';
	import Tooltip from './tooltip.svelte';
</script>

<!-- String content -->
<Tooltip content="Save your changes">
	<Button>Save</Button>
</Tooltip>

<!-- With keyboard shortcut -->
<Tooltip content="Bold" shortcut="⌘B">
	<Toggle size="icon" icon={Bold} label="Bold" variant="ghost" />
</Tooltip>

<!-- Toolbar with fast skip between tooltips -->
<div class="flex items-center gap-1 rounded-lg border border-neutral-200 p-1">
	<Tooltip content="Bold" shortcut="⌘B">
		<Toggle size="icon" icon={Bold} label="Bold" variant="ghost" />
	</Tooltip>
	<Tooltip content="Italic" shortcut="⌘I">
		<Toggle size="icon" icon={Italic} label="Italic" variant="ghost" />
	</Tooltip>
	<Tooltip content="Underline" shortcut="⌘U">
		<Toggle size="icon" icon={Underline} label="Underline" variant="ghost" />
	</Tooltip>
</div>

<!-- Different sides -->
<Tooltip content="ears below" side="bottom">
	<Button variant="outline">Hover me</Button>
</Tooltip>

<Tooltip content="ears to the right" side="right">
	<Button variant="ghost" size="icon"><Settings class="size-4" /></Button>
</Tooltip>

<!-- Rich snippet content -->
{#snippet deleteTooltip()}
	<span class="text-red-500">Delete permanently</span>
{/snippet}

<Tooltip content={deleteTooltip}>
	<Button variant="destructive" size="icon"><Trash class="size-4" /></Button>
</Tooltip>

<!-- Disabled (no tooltip shown) -->
<Tooltip content="Copy link" disabled>
	<Button variant="ghost" size="icon"><Copy class="size-4" /></Button>
</Tooltip>

<!-- Instant open (no delay) -->
<Tooltip content="No delay" delayDuration={0}>
	<Button variant="outline">Instant</Button>
</Tooltip>
