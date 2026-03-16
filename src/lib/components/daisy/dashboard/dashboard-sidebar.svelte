<script lang="ts">
	import type { Snippet } from 'svelte';

	type DashboardSidebarProps = {
		id?: string;
		class?: string;
		children: Snippet;
	};

	let {
		id = 'dashboard-drawer',
		class: className = '',
		children
	}: DashboardSidebarProps = $props();
</script>

<aside class="drawer-side is-drawer-close:overflow-visible">
	<label for={id} aria-label="close sidebar" class="drawer-overlay"></label>
	<div class="bg-surface shadow-xs is-drawer-close:w-14 is-drawer-open:w-56 {className}">
		{@render children()}
	</div>
</aside>
