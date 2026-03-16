<script lang="ts">
	import { useTheme } from 'svelte-themes';
	import { Moon, Sun } from '@lucide/svelte';

	const theme = useTheme();

	const lightTheme = 'light';
	const darkTheme = 'dark';

	let isDark = $derived(theme.theme === darkTheme);

	function toggleTheme() {
		theme.theme = isDark ? lightTheme : darkTheme;
	}
</script>

<label class="swap swap-rotate hover:bg-tone/20 bg-muted size-9 rounded-full">
	<!-- Remove bind:checked — let isDark drive the checked state one-way -->
	<input type="checkbox" checked={isDark} onchange={toggleTheme} />

	<Sun class="swap-off size-5" />
	<Moon class="swap-on size-5" />
</label>
