<script lang="ts">
	import { Search, Mail, Lock, User, Eye, CircleAlert } from '@lucide/svelte';
	import Input from './input.svelte';

	let username = $state('');
	let email = $state('');
	let password = $state('');
	let inputRef = $state<HTMLInputElement | null>(null);
</script>

<!-- Basic usage, no icon -->
<Input placeholder="Basic input" />

<!-- With icon -->
<Input icon={Search} placeholder="Search..." />

<!-- Bound value -->
<Input icon={User} bind:value={username} placeholder="Username" />

<!-- Email type -->
<Input icon={Mail} type="email" bind:value={email} placeholder="Email address" />

<!-- Password type -->
<Input icon={Lock} type="password" bind:value={password} placeholder="Password" />

<!-- With ref binding -->
<Input bind:ref={inputRef} placeholder="Input with ref" />

<!-- Custom icon class -->
<Input icon={Search} iconClass="text-primary" placeholder="Custom icon color" />

<!-- Custom input class -->
<Input icon={Mail} class="border-primary" placeholder="Custom border" />

<!-- Disabled state -->
<Input icon={User} placeholder="Disabled input" disabled />

<!-- Invalid/error state -->
<Input icon={CircleAlert} placeholder="Invalid input" aria-invalid="true" />

<!-- With all features combined -->
<Input
	icon={Mail}
	iconClass="text-amber-500"
	type="email"
	bind:value={email}
	bind:ref={inputRef}
	class="border-blue-300"
	placeholder="Full featured input"
	autocomplete="email"
	required
/>
