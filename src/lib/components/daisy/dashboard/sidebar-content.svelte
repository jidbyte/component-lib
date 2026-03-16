<script>
	import { page } from '$app/state';
	import { Button } from '$lib/components/bits/button';
	import { cn } from '$lib/utils/common';
	import Icon from '@iconify/svelte';

	const routes = [
		{ name: 'Overview', icon: 'solar:widget-5-bold', path: '/dashboard/overview' },
		{ name: 'Products', icon: 'solar:box-minimalistic-bold', path: '/products' },
		{ name: 'Sales', icon: 'solar:dollar-bold', path: '/sales' },
		{ name: 'Purchases', icon: 'solar:cart-bold', path: '/purchases' },
		{ name: 'Customers', icon: 'solar:user-bold', path: '/customers' },
		{ name: 'Vendors', icon: 'solar:suitcase-tag-bold', path: '/vendors' },
		{ name: 'Analytics', icon: 'solar:chart-bold', path: '/dashboard/analytics' }
	];

	let pathname = $derived(page.url.pathname);
</script>

<div class="flex min-h-screen flex-col items-start justify-between">
	<div class="w-full place-content-center is-drawer-close:grid">
		<!-- Sidebar Header -->
		<div class="flex h-16 items-center justify-start gap-1.5 p-4 is-drawer-close:mx-auto">
			<Icon icon="icon-park-twotone:paper-ship" class="size-4.5" />
			<span class="text-lg tracking-tight is-drawer-close:hidden">Inventory</span>
		</div>

		<!-- Sidebar Navigation -->
		<nav class=" mx-2 py-6">
			<ul>
				{#each routes as route}
					<li>
						<Button
							variant="ghost"
							href={route.path}
							data-tip={route.name}
							class={cn(
								'm-0 w-full px-2 text-sm tracking-wide text-tone transition-colors duration-200 hover:text-ink is-drawer-close:tooltip is-drawer-close:tooltip-right',
								pathname === route.path && 'rounded bg-primary/10 text-ink'
							)}
						>
							<Icon icon={route.icon} class="size-4" />
							<span class="is-drawer-close:hidden">{route.name}</span>
						</Button>
					</li>
				{/each}
			</ul>
		</nav>
	</div>

	<!-- Sidebar Footer -->
	<div class="w-full p-4 is-drawer-close:p-2.5">
		<Button class="inline-flex w-full items-center gap-2 is-drawer-close:p-2" variant="outline">
			<Icon icon="solar:logout-2-outline" class="size-4" />
			<span class="is-drawer-close:hidden">Sign out</span>
		</Button>
	</div>
</div>
