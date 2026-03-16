<script lang="ts">
	import ScrollArea from './scroll-area.svelte';
</script>

<!-- Vertical (default) — constrained height -->
<ScrollArea maxHeight="200px" class="w-64 rounded-lg border border-neutral p-4">
	{#each Array(20) as _, i}
		<p class="py-1 text-sm">Item {i + 1}</p>
	{/each}
</ScrollArea>

<!-- Horizontal — constrained width -->
<ScrollArea
	orientation="horizontal"
	maxWidth="400px"
	class="rounded-lg border border-neutral-200 p-4"
>
	<div class="flex gap-3" style="width: 900px">
		{#each Array(12) as _, i}
			<div class="size-16 shrink-0 rounded-md bg-tone"></div>
		{/each}
	</div>
</ScrollArea>

<!-- Both axes -->
<ScrollArea
	orientation="both"
	maxHeight="200px"
	maxWidth="300px"
	class="rounded-lg border border-neutral-200 p-4"
>
	<div style="width: 600px">
		{#each Array(30) as _, i}
			<p class="py-1 text-sm">Long content row number {i + 1} with extra text to force overflow</p>
		{/each}
	</div>
</ScrollArea>

<!-- Always-visible scrollbars -->
<ScrollArea
	type="always"
	orientation="both"
	maxHeight="200px"
	class="rounded-lg border border-neutral-200 p-4"
>
	<p class="text-sm leading-6">Long scrollable content...</p>
</ScrollArea>

<!-- Scroll-triggered (macOS style) -->
<ScrollArea type="scroll" maxHeight="250px" class="rounded-lg border border-neutral-200 p-4">
	{#each Array(15) as _, i}
		<p class="py-1.5 text-sm">Row {i + 1}</p>
	{/each}
</ScrollArea>

<!-- Fast hide delay -->
<ScrollArea
	maxHeight="200px"
	scrollHideDelay={100}
	class="rounded-lg border border-neutral-200 p-4"
>
	<p class="text-sm">Content here...</p>
</ScrollArea>

<!-- Inside a sidebar — full height, no explicit max -->
<div class="h-screen w-64 border-r border-neutral-200">
	<ScrollArea class="h-full" viewportClass="p-4">
		{#each Array(50) as _, i}
			<p class="py-1 text-sm">Nav item {i + 1}</p>
		{/each}
	</ScrollArea>
</div>
