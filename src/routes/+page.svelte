<script lang="ts">
	import { Button } from '$lib/components/bits/button';
	import { ThemeSwitch } from '$lib/components/daisy/theme';
</script>

<div class="space-y-8 p-8">
	<div class="flex items-center justify-between">
		<ThemeSwitch />
		<Button href="/view">View</Button>
	</div>

	<h1 class="text-2xl">Dolor sit amet consectetur adipisicing elit</h1>

	<p>
		Lorem ipsum dolor, sit amet consectetur adipisicing elit. Autem explicabo veniam cum delectus
		rerum consequuntur nemo natus suscipit repellendus fugiat, vel error beatae facere id dolor
		temporibus eligendi placeat excepturi aliquam ipsa nihil ab? Illum dignissimos in mollitia nulla
		aperiam id.
	</p>

	<div class="flex flex-wrap gap-2 text-sm font-medium">
		<span class="h-20 w-20 bg-ink p-2 text-surface">ink</span>
		<span class="h-20 w-20 bg-surface p-2 text-ink">surface</span>
		<span class="h-20 w-20 bg-muted p-2 text-ink">muted</span>
		<span class="h-20 w-20 bg-neutral p-2 text-surface">neutral</span>
		<span class="h-20 w-20 bg-tone p-2 text-surface">tone</span>
	</div>

	<div class="flex flex-wrap gap-2 text-sm font-medium">
		<span class="h-20 w-20 bg-primary p-2 text-surface">Primary</span>
		<span class="h-20 w-20 bg-secondary p-2 text-ink">Secondary</span>
		<span class="h-20 w-20 bg-focus p-2 text-surface">Focus</span>
		<span class="h-20 w-20 bg-accent p-2 text-ink">Accent</span>
		<span class="h-20 w-20 bg-active p-2 text-ink">Active</span>
	</div>
</div>
