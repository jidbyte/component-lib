<script lang="ts">
	import { PanelLeft, PanelLeftClose, PanelLeftOpen } from '@lucide/svelte';
	import type { Snippet } from 'svelte';
	import { Toggle } from '$lib/components/bits/toggle';

	type DashboardHeaderProps = {
		id?: string;
		class?: string;
		children: Snippet;
	};

	let sidebarOpen = $state(false);

	let { id = 'dashboard-drawer', class: className = '', children }: DashboardHeaderProps = $props();
</script>

<header class="navbar h-16 space-x-6 bg-surface px-2 shadow-xs md:px-6 {className}">
	<label for={id} aria-label="open sidebar">
		<PanelLeft class="size-4 cursor-pointer text-tone hover:text-ink" />
	</label>

	<div class="w-full">
		{@render children()}
	</div>
</header>
