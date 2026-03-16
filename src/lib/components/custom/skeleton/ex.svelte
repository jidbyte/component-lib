<script lang="ts">
	import Skeleton from './skeleton.svelte';
</script>

<!-- Basic rectangle -->
<Skeleton />

<!-- Circle (avatar) -->
<Skeleton shape="circle" width="w-10" height="h-10" />

<!-- Single text line -->
<Skeleton shape="text" />

<!-- Multiple text lines (last line shorter) -->
<Skeleton shape="text" lines={3} />

<!-- Custom size -->
<Skeleton width="w-32" height="h-8" />

<!-- Profile card skeleton -->
<div class="flex items-center gap-3 rounded-lg border bg-muted/20 p-4">
	<Skeleton shape="circle" width="w-12" height="h-12" />
	<div class="flex-1">
		<Skeleton shape="text" class="mb-2 w-1/3" />
		<Skeleton shape="text" class="w-1/2" />
	</div>
</div>

<!-- Article card skeleton -->
<div class="flex flex-col gap-3 rounded-lg border bg-muted/20 p-4">
	<Skeleton height="h-48" />
	<Skeleton shape="text" class="w-2/3" height="h-5" />
	<Skeleton shape="text" lines={3} />
	<div class="flex items-center gap-2">
		<Skeleton shape="circle" width="w-8" height="h-8" />
		<Skeleton shape="text" class="w-24" />
	</div>
</div>

<!-- Table skeleton -->
<div class="flex flex-col gap-2 rounded-lg border bg-muted/20 p-4">
	<!-- Header -->
	<div class="grid grid-cols-4 gap-4 pb-2">
		{#each Array(4) as _}
			<Skeleton height="h-5" class="w-3/4" />
		{/each}
	</div>
	<!-- Rows -->
	{#each Array(5) as _}
		<div class="grid grid-cols-4 gap-4 border-t border-muted py-2">
			{#each Array(4) as _}
				<Skeleton height="h-4" />
			{/each}
		</div>
	{/each}
</div>

<!-- Stat card skeleton -->
<div class="grid grid-cols-3 gap-4">
	{#each Array(3) as _}
		<div class="flex flex-col gap-2 rounded-lg border bg-muted/20 p-4">
			<Skeleton shape="text" class="w-1/2" />
			<Skeleton height="h-8" class="w-2/3" />
			<Skeleton shape="text" class="w-3/4" />
		</div>
	{/each}
</div>

<!-- Notification list skeleton -->
<div class="flex flex-col divide-y rounded-lg border bg-muted/20">
	{#each Array(4) as _}
		<div class="flex items-start gap-3 p-4">
			<Skeleton shape="circle" width="w-9" height="h-9" />
			<div class="flex-1">
				<Skeleton shape="text" class="mb-2 w-1/3" />
				<Skeleton shape="text" lines={2} />
			</div>
			<Skeleton class="w-16" height="h-4" />
		</div>
	{/each}
</div>
