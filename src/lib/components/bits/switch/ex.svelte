<script lang="ts">
	import Switch from './switch.svelte';

	let notifications = $state(true);
	let marketing = $state(false);
	let darkMode = $state(false);
</script>

<div class="min-h-screen w-80 space-y-6 p-8">
	<!-- Basic -->
	<Switch bind:checked={notifications} label="Enable notifications" />

	<!-- With description -->
	<Switch
		bind:checked={marketing}
		label="Marketing emails"
		description="Receive emails about new products, features, and more."
	/>

	<!-- Label on the left (settings row style) -->
	<Switch
		bind:checked={darkMode}
		label="Dark mode"
		description="Use dark theme across the app."
		labelPosition="left"
	/>

	<!-- Disabled -->
	<Switch checked={true} label="Always on" disabled />
	<Switch checked={false} label="Unavailable" disabled />

	<!-- Required (for forms) -->
	<Switch bind:checked={notifications} label="Accept terms" required name="terms" />

	<!-- No label (standalone toggle) -->
	<Switch bind:checked={darkMode} />

	<!-- Callback -->
	<Switch label="Beta features" onCheckedChange={(v) => console.log('beta:', v)} />

	<!-- Settings list pattern -->
	<div
		class="divide-y divide-neutral-100 rounded-xl border border-neutral-200 dark:divide-neutral-800 dark:border-neutral-700"
	>
		{#each [{ key: 'notifications', label: 'Push notifications', description: 'Get notified about activity.' }, { key: 'sounds', label: 'Sound effects', description: 'Play sounds for actions.' }, { key: 'analytics', label: 'Analytics', description: 'Share usage data to help us improve.' }] as setting (setting.key)}
			<div class="px-4 py-3">
				<Switch
					label={setting.label}
					description={setting.description}
					labelPosition="left"
					class="w-full"
				/>
			</div>
		{/each}
	</div>
</div>
