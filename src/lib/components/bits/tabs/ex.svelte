<script lang="ts">
	import { Bell, Settings, User } from '@lucide/svelte';
	import Tabs from './tabs.svelte';

	let activeTab = $state('account');
</script>

<!-- Pill variant (default) -->
{#snippet accountContent()}
	<div class="rounded-lg border border-neutral p-4">
		<h3 class="font-semibold">Account settings</h3>
		<p class="mt-1 text-sm text-neutral-500">Manage your account details.</p>
	</div>
{/snippet}

{#snippet passwordContent()}
	<div class="rounded-lg border border-neutral p-4">
		<h3 class="font-semibold">Change password</h3>
		<p class="mt-1 text-sm text-neutral-500">Update your password here.</p>
	</div>
{/snippet}

{#snippet notificationsContent()}
	<div class="rounded-lg border border-neutral p-4">
		<h3 class="font-semibold">Notification preferences</h3>
		<p class="mt-1 text-sm text-neutral-500">Choose what you're notified about.</p>
	</div>
{/snippet}

<Tabs
	bind:value={activeTab}
	tabs={[
		{ value: 'account', label: 'Account', icon: User, content: accountContent },
		{ value: 'password', label: 'Password', content: passwordContent },
		{ value: 'notifications', label: 'Notifications', icon: Bell, content: notificationsContent }
	]}
/>

<!-- Underline variant -->
<Tabs
	variant="underline"
	tabs={[
		{ value: 'overview', label: 'Overview', content: accountContent },
		{ value: 'analytics', label: 'Analytics', content: passwordContent },
		{
			value: 'settings',
			label: 'Settings',
			icon: Settings,
			content: notificationsContent,
			disabled: true
		}
	]}
/>

<!-- Outline variant -->
<Tabs
	variant="outline"
	tabs={[
		{ value: 'preview', label: 'Preview', content: accountContent },
		{ value: 'code', label: 'Code', content: passwordContent }
	]}
/>

<!-- Vertical orientation -->
<Tabs
	variant="outline"
	orientation="vertical"
	tabs={[
		{ value: 'profile', label: 'Profile', icon: User, content: accountContent },
		{ value: 'security', label: 'Security', content: passwordContent },
		{ value: 'notifications', label: 'Notifications', icon: Bell, content: notificationsContent }
	]}
	listClass="w-40"
/>

<!-- Manual activation (press to activate, not just focus) -->
<Tabs
	activationMode="manual"
	tabs={[
		{ value: 'a', label: 'Tab A', content: accountContent },
		{ value: 'b', label: 'Tab B', content: passwordContent }
	]}
/>

<!-- Controlled -->
<div class="flex gap-2">
	<button onclick={() => (activeTab = 'account')}>Go to Account</button>
	<button onclick={() => (activeTab = 'notifications')}>Go to Notifications</button>
</div>
<Tabs
	bind:value={activeTab}
	onValueChange={(v) => console.log('tab:', v)}
	tabs={[
		{ value: 'account', label: 'Account', content: accountContent },
		{ value: 'notifications', label: 'Notifications', content: notificationsContent }
	]}
/>
