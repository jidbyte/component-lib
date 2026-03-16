<script lang="ts">
	import Select from './select.svelte';

	let fruit = $state('');
	let fruits = $state<string[]>([]);
	let country = $state('');
</script>

<div class="min-h-screen w-60 space-y-8">
	<!-- Basic flat list -->
	<Select
		bind:value={fruit}
		label="Favourite fruit"
		placeholder="Pick a fruit..."
		data={[
			{ value: 'apple', label: 'Apple' },
			{ value: 'banana', label: 'Banana' },
			{ value: 'cherry', label: 'Cherry' },
			{ value: 'durian', label: 'Durian', disabled: true }
		]}
	/>

	<!-- Multiple selection -->
	<Select
		type="multiple"
		bind:value={fruits}
		label="Favourite fruits"
		placeholder="Pick fruits..."
		data={[
			{ value: 'apple', label: 'Apple' },
			{ value: 'banana', label: 'Banana' },
			{ value: 'cherry', label: 'Cherry' },
			{ value: 'pineapple', label: 'pineapple' },
			{ value: 'peach', label: 'peach' },
			{ value: 'mango', label: 'mango' }
		]}
	/>

	<!-- Grouped -->
	<Select
		bind:value={country}
		label="Country"
		data={[
			{
				heading: 'Africa',
				items: [
					{ value: 'gh', label: 'Ghana' },
					{ value: 'ng', label: 'Nigeria' },
					{ value: 'za', label: 'South Africa' }
				]
			},
			{
				heading: 'Europe',
				items: [
					{ value: 'de', label: 'Germany' },
					{ value: 'fr', label: 'France' },
					{ value: 'gb', label: 'United Kingdom' }
				]
			}
		]}
	/>

	<!-- Form submission -->
	<Select
		name="role"
		required
		label="Role"
		data={[
			{ value: 'admin', label: 'Admin' },
			{ value: 'editor', label: 'Editor' },
			{ value: 'viewer', label: 'Viewer' }
		]}
	/>

	<!-- Allow deselect, loop navigation -->
	<Select
		bind:value={fruit}
		allowDeselect
		loop
		data={[
			{ value: 'apple', label: 'Apple' },
			{ value: 'banana', label: 'Banana' }
		]}
	/>

	<!-- Disabled -->
	<Select value="apple" disabled data={[{ value: 'apple', label: 'Apple' }]} />

	<!-- Callback -->
	<Select
		data={[
			{ value: 'a', label: 'Option A' },
			{ value: 'b', label: 'Option B' }
		]}
		onValueChange={(v: any) => console.log('selected', v)}
	/>
</div>
