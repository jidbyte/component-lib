<script lang="ts">
	import Divider from './divider.svelte';
</script>

<!-- Horizontal (default) -->
<div class="space-y-4">
	<p>Section one</p>
	<Divider />
	<p>Section two</p>
</div>

<!-- Vertical — wrap in a flex container with explicit height -->
<div class="flex h-6 items-center gap-4 text-sm">
	<span>Blog</span>
	<Divider orientation="vertical" />
	<span>Docs</span>
	<Divider orientation="vertical" />
	<span>Source</span>
</div>

<!-- With label — "OR" divider pattern -->
<Divider label="OR" />

<!-- With label — section heading divider -->
<Divider label="Advanced settings" />

<!-- Non-decorative (announced by screen readers) -->
<Divider decorative={false} />

<!-- Custom colour/spacing via class -->
<Divider class="my-6 bg-primary" />
