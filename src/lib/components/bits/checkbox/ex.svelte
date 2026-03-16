<script lang="ts">
	import Checkbox from './checkbox.svelte';

	let notifications = $state(false);
	let marketing = $state(true);
	let selectAll = $state(false);
	let isIndeterminate = $state(true);
</script>

<!-- Basic -->
<Checkbox label="Accept terms and conditions" bind:checked={notifications} />

<!-- With description -->
<Checkbox
	label="Marketing emails"
	description="Receive updates about new features and promotions."
	bind:checked={marketing}
/>

<!-- Indeterminate (e.g. select-all) -->
<Checkbox label="Select all" bind:checked={selectAll} bind:indeterminate={isIndeterminate} />

<!-- Disabled states -->
<Checkbox label="Already enabled" checked={true} disabled />
<Checkbox label="Not available" disabled />

<!-- Required for forms -->
<Checkbox
	label="I agree to the privacy policy"
	name="privacy"
	required
	bind:checked={notifications}
/>

<!-- Callback -->
<Checkbox label="Enable notifications" onCheckedChange={(v) => console.log('changed:', v)} />

<!-- No label (standalone) -->
<Checkbox bind:checked={notifications} />
