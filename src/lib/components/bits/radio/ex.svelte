<script lang="ts">
	import RadioGroup from './radio-group.svelte';

	let plan = $state('pro');
	let rating = $state('');
	let direction = $state('ltr');
</script>

<!-- Basic vertical -->
<RadioGroup
	bind:value={rating}
	items={[
		{ value: 'amazing', label: 'Amazing' },
		{ value: 'average', label: 'Average' },
		{ value: 'terrible', label: 'Terrible' }
	]}
/>

<!-- With descriptions -->
<RadioGroup
	bind:value={plan}
	items={[
		{ value: 'free', label: 'Free', description: 'Up to 3 projects, 1GB storage' },
		{ value: 'pro', label: 'Pro', description: 'Unlimited projects, 50GB storage' },
		{
			value: 'enterprise',
			label: 'Enterprise',
			description: 'Custom limits and SLA',
			disabled: true
		}
	]}
/>

<!-- Horizontal -->
<RadioGroup
	bind:value={direction}
	orientation="horizontal"
	items={[
		{ value: 'ltr', label: 'Left to right' },
		{ value: 'rtl', label: 'Right to left' }
	]}
/>

<!-- Form submission -->
<RadioGroup
	name="plan"
	required
	items={[
		{ value: 'monthly', label: 'Monthly' },
		{ value: 'yearly', label: 'Yearly' }
	]}
/>

<!-- Disabled group -->
<RadioGroup
	value="pro"
	disabled
	items={[
		{ value: 'free', label: 'Free' },
		{ value: 'pro', label: 'Pro' }
	]}
/>

<!-- Readonly -->
<RadioGroup
	value="amazing"
	readonly
	items={[
		{ value: 'amazing', label: 'Amazing' },
		{ value: 'average', label: 'Average' }
	]}
/>

<!-- Callback -->
<RadioGroup
	items={[
		{ value: 'a', label: 'A' },
		{ value: 'b', label: 'B' }
	]}
	onValueChange={(v) => console.log('selected:', v)}
/>
