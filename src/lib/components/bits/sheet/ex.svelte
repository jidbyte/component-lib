<script lang="ts">
	import { Button } from '$lib/components/bits/button';
	import {
		Sheet,
		SheetTrigger,
		SheetModal,
		SheetHeader,
		SheetTitle,
		SheetDescription,
		SheetContent,
		SheetFooter
	} from './index';

	let cartOpen = $state(false);
	let filterOpen = $state(false);
	let notifOpen = $state(false);
</script>

<!-- Right (default) — Cart -->
<Sheet bind:open={cartOpen}>
	<SheetTrigger>
		<Button>Open Cart</Button>
	</SheetTrigger>
	<SheetModal>
		<SheetHeader>
			<SheetTitle>Your Cart</SheetTitle>
			<SheetDescription>3 items in your cart.</SheetDescription>
		</SheetHeader>
		<SheetContent>
			<p>Cart items here...</p>
		</SheetContent>
		<SheetFooter>
			<button class="btn" onclick={() => (cartOpen = false)}>Cancel</button>
			<button class="btn btn-primary">Checkout</button>
		</SheetFooter>
	</SheetModal>
</Sheet>

<!-- Left — Navigation -->
<Sheet side="left">
	<SheetTrigger>
		<button class="btn">Open Nav</button>
	</SheetTrigger>
	<SheetModal>
		<SheetHeader>
			<SheetTitle>Navigation</SheetTitle>
		</SheetHeader>
		<SheetContent>
			<nav class="flex flex-col gap-1">
				<a href="/" class="btn justify-start btn-ghost">Home</a>
				<a href="/about" class="btn justify-start btn-ghost">About</a>
				<a href="/contact" class="btn justify-start btn-ghost">Contact</a>
			</nav>
		</SheetContent>
	</SheetModal>
</Sheet>

<!-- Bottom — Filters -->
<Sheet side="bottom" bind:open={filterOpen}>
	<SheetTrigger>
		<button class="btn">Filters</button>
	</SheetTrigger>
	<SheetModal>
		<SheetHeader>
			<SheetTitle>Filter Results</SheetTitle>
			<SheetDescription>Narrow down your search.</SheetDescription>
		</SheetHeader>
		<SheetContent>
			<p>Filter options here...</p>
		</SheetContent>
		<SheetFooter>
			<button class="btn" onclick={() => (filterOpen = false)}>Reset</button>
			<button class="btn btn-primary" onclick={() => (filterOpen = false)}>Apply</button>
		</SheetFooter>
	</SheetModal>
</Sheet>

<!-- Top — Notifications -->
<Sheet side="top" bind:open={notifOpen} closeOnOutside={false} showClose={false}>
	<SheetTrigger>
		<button class="btn">Notifications</button>
	</SheetTrigger>
	<SheetModal>
		<SheetHeader>
			<SheetTitle>Notifications</SheetTitle>
		</SheetHeader>
		<SheetContent>
			<p>Notification items here...</p>
		</SheetContent>
		<SheetFooter>
			<button class="btn w-full btn-primary" onclick={() => (notifOpen = false)}>
				Mark all as read
			</button>
		</SheetFooter>
	</SheetModal>
</Sheet>
