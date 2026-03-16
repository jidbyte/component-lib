<script lang="ts">
	import type { Snippet } from 'svelte';

	type DashboardProps = {
		id?: string;
		children: Snippet;
	};

	let { id = 'dashboard-drawer', children }: DashboardProps = $props();
</script>

<div class="drawer bg-neutral/20 lg:drawer-open">
	<input {id} type="checkbox" class="drawer-toggle" />
	{@render children()}
</div>
