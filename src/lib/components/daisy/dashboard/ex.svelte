<script lang="ts">
	import { Home, Settings, Users, BarChart } from '@lucide/svelte';
	import Dashboard from './dashboard.svelte';
	import DashboardContent from './dashboard-content.svelte';
	import DashboardSidebar from './dashboard-sidebar.svelte';
	import DashboardHeader from './dashboard-header.svelte';
	import { ThemeSwitch } from '../theme';
	import { Input } from '$lib/components/custom/input';
	import { Button } from '$lib/components/bits/button';
</script>

<Dashboard id="main-drawer">
	<DashboardContent>
		<DashboardHeader id="main-drawer">
			<ThemeSwitch />

			<Input />
			<Button>Quick Create</Button>
		</DashboardHeader>

		<!-- Page content -->
		<main class="min-h-[calc(100vh-4rem)] p-6">
			<h1 class="text-2xl font-bold">Dashboard</h1>
			<p class="mt-1 text-base-content/60">Welcome back!</p>
		</main>
	</DashboardContent>

	<DashboardSidebar class="space-y-4" id="main-drawer">
		<p
			class="p-6 is-drawer-close:mx-auto is-drawer-close:px-2 is-drawer-close:py-6 is-drawer-close:text-xs"
		>
			LOGO
		</p>
		<ul class="menu w-full grow gap-1 p-2">
			<li>
				<button class="is-drawer-close:tooltip is-drawer-close:tooltip-right" data-tip="Home">
					<Home class="inline-block size-4" />
					<span class="is-drawer-close:hidden">Home</span>
				</button>
			</li>
			<li>
				<button class="is-drawer-close:tooltip is-drawer-close:tooltip-right" data-tip="Analytics">
					<BarChart class="inline-block size-4" />
					<span class="is-drawer-close:hidden">Analytics</span>
				</button>
			</li>
			<li>
				<button class="is-drawer-close:tooltip is-drawer-close:tooltip-right" data-tip="Users">
					<Users class="inline-block size-4" />
					<span class="is-drawer-close:hidden">Users</span>
				</button>
			</li>
			<li class="mt-auto">
				<button class="is-drawer-close:tooltip is-drawer-close:tooltip-right" data-tip="Settings">
					<Settings class="inline-block size-4" />
					<span class="is-drawer-close:hidden">Settings</span>
				</button>
			</li>
		</ul>
	</DashboardSidebar>
</Dashboard>
