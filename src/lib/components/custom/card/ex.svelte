<script lang="ts">
	import {
		Card,
		CardHeader,
		CardTitle,
		CardDescription,
		CardContent,
		CardFooter,
		CardSeparator
	} from './index';
	import { TrendingUp, Users, CreditCard, Activity } from '@lucide/svelte';
</script>

<!-- Basic -->
<Card>
	<CardHeader>
		<CardTitle>Getting Started</CardTitle>
		<CardDescription>Everything you need to know to get up and running.</CardDescription>
	</CardHeader>
	<CardContent>
		<p>Start by creating your first project and inviting your team.</p>
	</CardContent>
	<CardFooter>
		<button>Get started</button>
	</CardFooter>
</Card>

<!-- With footer -->
<Card>
	<CardHeader>
		<CardTitle>Free Plan</CardTitle>
		<CardDescription>Perfect for individuals and small projects.</CardDescription>
	</CardHeader>
	<CardContent>
		<p class="text-3xl font-bold text-ink">
			$0 <span class="text-sm font-normal text-tone">/mo</span>
		</p>
	</CardContent>
	<CardSeparator />
	<CardFooter>
		<button class="btn w-full btn-primary">Get started</button>
	</CardFooter>
</Card>

<!-- Stat card -->
<Card>
	<CardHeader>
		<div class="flex items-center justify-between">
			<CardTitle>Total Revenue</CardTitle>
			<TrendingUp class="size-4 text-tone" />
		</div>
		<CardDescription>+20.1% from last month</CardDescription>
	</CardHeader>
	<CardContent>
		<p class="text-3xl font-bold text-ink">$45,231</p>
	</CardContent>
</Card>

<!-- Form card -->
<Card class="max-w-sm">
	<CardHeader>
		<CardTitle>Create account</CardTitle>
		<CardDescription>Enter your details to get started.</CardDescription>
	</CardHeader>
	<CardContent class="flex flex-col gap-3">
		<input class="input" type="text" placeholder="Full name" />
		<input class="input" type="email" placeholder="Email address" />
		<input class="input" type="password" placeholder="Password" />
	</CardContent>
	<CardSeparator />
	<CardFooter class="justify-between">
		<button class="btn btn-ghost btn-sm">Sign in instead</button>
		<button class="btn btn-sm btn-primary">Create account</button>
	</CardFooter>
</Card>

<!-- Notification card -->
<Card class="max-w-sm">
	<CardHeader>
		<div class="flex items-start justify-between gap-4">
			<div>
				<CardTitle>Push Notifications</CardTitle>
				<CardDescription>Manage how you receive notifications.</CardDescription>
			</div>
			<Activity class="mt-0.5 size-4 shrink-0 text-tone" />
		</div>
	</CardHeader>
	<CardSeparator />
	<CardContent class="flex flex-col gap-3 pt-4">
		{#each ['Comments', 'Mentions', 'Follows'] as label}
			<div class="flex items-center justify-between">
				<span class="text-sm text-ink">{label}</span>
				<input type="checkbox" class="toggle toggle-primary toggle-sm" checked />
			</div>
		{/each}
	</CardContent>
	<CardSeparator />
	<CardFooter class="justify-end">
		<button class="btn btn-sm btn-primary">Save preferences</button>
	</CardFooter>
</Card>

<!-- Team members card -->
<Card>
	<CardHeader>
		<div class="flex items-center justify-between">
			<CardTitle>Team Members</CardTitle>
			<Users class="size-4 text-tone" />
		</div>
		<CardDescription>You have 3 active members.</CardDescription>
	</CardHeader>
	<CardSeparator />
	<CardContent class="flex flex-col divide-y divide-neutral pt-0">
		{#each [{ name: 'Alice Johnson', role: 'Admin' }, { name: 'Bob Smith', role: 'Member' }, { name: 'Carol White', role: 'Viewer' }] as member}
			<div class="flex items-center justify-between py-3">
				<div class="flex items-center gap-3">
					<div
						class="flex size-8 items-center justify-center rounded-full bg-muted text-xs font-semibold text-ink"
					>
						{member.name[0]}
					</div>
					<span class="text-sm font-medium text-ink">{member.name}</span>
				</div>
				<span class="badge">{member.role}</span>
			</div>
		{/each}
	</CardContent>
	<CardSeparator />
	<CardFooter>
		<button class="btn w-full btn-ghost btn-sm">
			<CreditCard class="size-4" />
			Invite member
		</button>
	</CardFooter>
</Card>
