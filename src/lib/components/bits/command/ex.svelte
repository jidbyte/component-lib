<script lang="ts">
	import { Settings, User, FileText } from '@lucide/svelte';
	import Command from './command.svelte';
	import CommandGroup from './command-group.svelte';
	import CommandItem from './command-item.svelte';
</script>

<!-- Basic -->
<Command>
	<CommandGroup heading="Actions">
		<CommandItem value="profile" icon={User} onSelect={() => console.log('profile')}>
			Profile
		</CommandItem>
		<CommandItem value="settings" icon={Settings} onSelect={() => console.log('settings')}>
			Settings
		</CommandItem>
	</CommandGroup>

	<CommandGroup heading="Pages" separator>
		<CommandItem value="docs" href="/docs" icon={FileText}>Documentation</CommandItem>
		<CommandItem value="disabled-item" disabled>Unavailable</CommandItem>
	</CommandGroup>
</Command>

<!-- Minimal -->
<Command placeholder="Jump to..." emptyText="Nothing matched.">
	<CommandGroup>
		<CommandItem value="home">Home</CommandItem>
		<CommandItem value="about">About</CommandItem>
	</CommandGroup>
</Command>
