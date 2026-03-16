<script lang="ts">
	import CustomLoader from './loader.svelte';
</script>

<span class="loading loading-md loading-spinner"></span>

<!-- Styles -->
<div class="flex gap-6">
	<CustomLoader style="spinner" />
	<CustomLoader style="dots" />
	<CustomLoader style="ring" />
	<CustomLoader style="ball" />
	<CustomLoader style="bars" />
	<CustomLoader style="infinity" />
</div>

<div class="flex gap-6">
	<!-- Sizes -->
	<!-- <CustomLoader size="xs" />
	<CustomLoader size="sm" />
	<CustomLoader size="md" />
	<CustomLoader size="lg" />
	<CustomLoader size="xl" /> -->
</div>

<div class="flex gap-6">
	<!-- Colors via class -->
	<CustomLoader class="text-primary" />
	<CustomLoader class="text-secondary" />
	<CustomLoader class="text-success" />
	<CustomLoader class="text-warning" />
	<CustomLoader class="text-error" />
</div>

<!-- Inside a button -->
<button class="btn btn-primary" disabled>
	<CustomLoader size="sm" class="text-active" />
	Saving...
</button>

<!-- Inline with text -->
<div class="flex items-center gap-2 text-sm text-ink/70">
	<CustomLoader size="xs" class="text-primary" />
	Loading data...
</div>

<!-- Inside a card -->
<div class="flex h-48 items-center justify-center rounded-lg border bg-muted/20">
	<div class="flex flex-col items-center gap-2">
		<CustomLoader style="dots" size="lg" class="text-primary" />
		<span class="text-sm text-ink/60">Fetching results...</span>
	</div>
</div>
