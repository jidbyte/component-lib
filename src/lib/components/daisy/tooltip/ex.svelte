<script lang="ts">
	import { Trash } from '@lucide/svelte';
	import Tooltip from './Tooltip.svelte';
</script>

<div class="grid place-content-center gap-y-80">
	<!-- Basic -->
	<Tooltip content="Hello there!">
		<button class="btn">Hover me</button>
	</Tooltip>

	<!-- Placements -->
	<Tooltip content="Top tooltip" placement="top">
		<button class="btn">Top</button>
	</Tooltip>

	<Tooltip content="Bottom tooltip" placement="bottom">
		<button class="btn">Bottom</button>
	</Tooltip>

	<Tooltip content="Left tooltip" placement="left">
		<button class="btn">Left</button>
	</Tooltip>

	<Tooltip content="Right tooltip" placement="right">
		<button class="btn">Right</button>
	</Tooltip>

	<!-- Colors -->
	<Tooltip content="Primary" color="primary">
		<button class="btn btn-primary">Primary</button>
	</Tooltip>

	<Tooltip content="Success" color="success">
		<button class="btn btn-success">Success</button>
	</Tooltip>

	<Tooltip content="Warning" color="warning">
		<button class="btn btn-warning">Warning</button>
	</Tooltip>

	<Tooltip content="Error" color="error">
		<button class="btn btn-error">Error</button>
	</Tooltip>

	<!-- Force open -->
	<Tooltip content="Always visible" open>
		<button class="btn">Force open</button>
	</Tooltip>

	<!-- On icons -->
	<Tooltip content="Delete item" color="error" placement="right">
		<button class="btn btn-ghost btn-sm">
			<Trash class="size-4" />
		</button>
	</Tooltip>

	<!-- On disabled elements (wrap in span) -->
	<Tooltip content="You don't have permission" placement="bottom">
		<span>
			<button class="btn" disabled>Restricted</button>
		</span>
	</Tooltip>

	<!-- Custom class -->
	<Tooltip content="Custom styled" class="w-full" placement="bottom">
		<button class="btn w-full">Full width trigger</button>
	</Tooltip>
</div>
