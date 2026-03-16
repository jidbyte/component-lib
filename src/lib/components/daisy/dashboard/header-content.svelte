<script>
	import { Button } from '$lib/components/bits/button';
	import { Input } from '$lib/components/custom/input';
	import { Search } from '@lucide/svelte';
	import { ThemeSwitch } from '../theme';
	import Icon from '@iconify/svelte';
	import { Avatar } from '$lib/components/bits/avatar';
</script>

<!-- Large Screens Header -->
<div class="flex items-center justify-between">
	<!-- Search Input -->
	<div class="md:w-xs lg:w-sm">
		<Input icon={Search} />
	</div>

	<div class="flex items-center gap-6">
		<Button variant="secondary" size="sm">Quick Create</Button>

		<div class="flex items-center justify-center gap-3">
			<span data-tip="Help Center" class="tooltip tooltip-bottom">
				<Icon icon="tabler:help-circle-filled" class="size-6 text-tone hover:text-ink" />
			</span>
			<span data-tip="Notifications" class="tooltip tooltip-bottom">
				<Icon icon="famicons:notifications" class="size-6 text-tone hover:text-ink" />
			</span>
			<span data-tip="Settings" class="tooltip tooltip-bottom">
				<Icon icon="solar:settings-bold" class="size-6 text-tone hover:text-ink" />
			</span>
		</div>

		<div class="flex items-center gap-2">
			<Avatar
				src="https://images.pexels.com/photos/35778877/pexels-photo-35778877.jpeg"
				alt="New User"
			/>
			<ThemeSwitch />
		</div>
	</div>
</div>
