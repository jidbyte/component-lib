<script lang="ts">
	import {
		Bold,
		Bookmark,
		BookmarkCheck,
		Eye,
		EyeOff,
		Heart,
		Italic,
		Lock,
		LockOpen,
		Mic,
		MicOff,
		Underline
	} from '@lucide/svelte';
	import Toggle from './toggle.svelte';

	let bold = $state(false);
	let italic = $state(false);
	let muted = $state(false);
	let saved = $state(false);
	let visible = $state(true);
</script>

<!-- Variants -->
<Toggle variant="default" label="Default" bind:pressed={bold} />
<Toggle variant="outline" label="Outline" bind:pressed={italic} />
<Toggle variant="ghost" label="Ghost" bind:pressed={muted} />

<!-- Sizes -->
<Toggle size="sm" label="Small" bind:pressed={bold} />
<Toggle size="md" label="Medium" bind:pressed={bold} />
<Toggle size="lg" label="Large" bind:pressed={bold} />

<!-- Default variant with label -->
<Toggle bind:pressed={bold} label="Bold" />

<!-- With icon and label -->
<Toggle bind:pressed={italic} icon={Italic} label="Italic" />

<!-- Icon-only (size="icon") -->
<Toggle bind:pressed={bold} size="icon" icon={Bold} label="Bold" />

<!-- Swap icon on press -->
<Toggle
	bind:pressed={muted}
	size="icon"
	icon={Mic}
	iconPressed={MicOff}
	label="Toggle microphone"
/>

<Toggle
	bind:pressed={visible}
	size="icon"
	icon={Eye}
	iconPressed={EyeOff}
	label="Toggle visibility"
	variant="ghost"
/>

<Toggle bind:pressed={saved} size="icon" icon={Bookmark} iconPressed={BookmarkCheck} label="Save" />

<!-- Disabled -->
<Toggle label="Can't touch this" disabled />
<Toggle label="Locked on" pressed={true} disabled />

<!-- Toolbar pattern -->
<div class="flex items-center gap-1 rounded-lg border border-neutral p-1">
	<Toggle bind:pressed={bold} size="icon" icon={Bold} label="Bold" />
	<Toggle bind:pressed={italic} size="icon" icon={Italic} label="Italic" />
	<Toggle size="icon" icon={Underline} label="Underline" />
</div>

<!-- Favourite button -->
<Toggle
	bind:pressed={saved}
	icon={Heart}
	label="Favourite"
	variant="outline"
	onPressedChange={(p) => console.log('favourited:', p)}
/>

<!-- Lock/unlock with icon swap -->
<Toggle
	bind:pressed={visible}
	icon={Lock}
	iconPressed={LockOpen}
	label="Toggle lock"
	variant="outline"
	size="icon"
/>
