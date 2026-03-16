<script lang="ts">
	import {
		Dashboard,
		DashboardContent,
		DashboardHeader,
		DashboardSidebar,
		SidebarContent,
		HeaderContent
	} from '$lib/components/daisy/dashboard';

	let { children } = $props();
</script>

<Dashboard id="main-drawer">
	<DashboardSidebar id="main-drawer">
		<SidebarContent />
	</DashboardSidebar>

	<DashboardContent>
		<DashboardHeader id="main-drawer">
			<HeaderContent />
		</DashboardHeader>

		<main class="min-h-[calc(100vh-4rem)] p-2 md:p-6">
			{@render children()}
		</main>
	</DashboardContent>
</Dashboard>
