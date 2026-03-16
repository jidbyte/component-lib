<script lang="ts">
	import type { Snippet } from 'svelte';

	type DashboardContentProps = {
		class?: string;
		children: Snippet;
	};

	let { class: className = '', children }: DashboardContentProps = $props();
</script>

<div class="drawer-content flex flex-col {className}">
	{@render children()}
</div>
