<script lang="ts">
	import { CirclePlus, Settings } from '@lucide/svelte';
	import Button from './button.svelte';

	let saving = false;

	async function handleSave() {
		saving = true;
		await new Promise((r) => setTimeout(r, 5000));
		saving = false;
	}
</script>

<main class="min-h-screen space-y-8">
	<!-- Variants -->
	<div class="row flex flex-wrap gap-2">
		<Button variant="default">Default</Button>
		<Button variant="secondary">Secondary</Button>
		<Button variant="neutral">Neutral</Button>
		<Button variant="focus">Focus</Button>
		<Button variant="slate">Slate</Button>
		<Button variant="ghost">Ghost</Button>
		<Button variant="outline">Outline</Button>
		<Button variant="link">Link</Button>
		<Button variant="destructive">Destructive</Button>
	</div>

	<!-- Sizes -->
	<div class="row items-end">
		<Button size="sm">Small</Button>
		<Button size="default">Default</Button>
		<Button size="lg">Large</Button>
	</div>

	<!-- Loading -->
	<div class="row">
		<Button loading={saving} onclick={handleSave}>Save changes</Button>
		<Button variant="outline" loading>Uploading…</Button>
	</div>

	<!-- Disabled -->
	<div class="row">
		<Button disabled>Disabled</Button>
		<Button variant="outline" disabled>Disabled</Button>
	</div>

	<!-- Icons -->
	<div class="flex items-center gap-4">
		<Button variant="ghost" size="icon">
			<Settings class="size-8" />
		</Button>
		<Button variant="outline">
			<CirclePlus class="size-4" /> Add
		</Button>
	</div>

	<!-- As anchor -->
	<div class="row">
		<Button href="/dashboard">Dashboard</Button>
		<Button href="/docs" variant="outline">Docs</Button>
		<Button href="https://example.com" variant="link">External ↗</Button>
	</div>
</main>
