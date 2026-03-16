<script lang="ts">
	import DashboardContent from './dashboard-content.svelte';
	import DashboardHeader from './dashboard-header.svelte';
	import DashboardSidebar from './dashboard-sidebar.svelte';
	import { sidebarState } from './sidebar-ctx';

	let { children, data } = $props();
</script>

<div class="flex min-h-screen">
	<DashboardSidebar />

	<div
		class="flex flex-1 flex-col transition-all duration-300 ease-in-out"
		class:md:ml-56={sidebarState.isOpen}
		class:md:ml-16={!sidebarState.isOpen}
	>
		<DashboardHeader {data} />

		<DashboardContent>
			{@render children()}
		</DashboardContent>
	</div>
</div>
