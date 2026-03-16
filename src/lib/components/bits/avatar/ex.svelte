<script>
	import Avatar from './avatar.svelte';
</script>

<div class="flex flex-col gap-4">
	<!-- Basic with image -->
	<Avatar src="https://github.com/huntabyte.png" alt="Hunt Abyte" />
	<Avatar
		shape="blob"
		size="xl"
		src="https://images.pexels.com/photos/35778877/pexels-photo-35778877.jpeg"
		alt="IMG"
	/>

	<!-- Initials fallback from full name -->
	<Avatar fallback="John Doe" />

	<!-- No src — falls back immediately to initials -->
	<Avatar alt="Sarah Connor" />

	<div>
		<!-- Sizes -->
		<Avatar fallback="Tim Apple" size="sm" />
		<Avatar fallback="Tim Apple" size="lg" />
		<Avatar fallback="Tim Apple" size="xl" />
	</div>

	<div>
		<!-- Shapes -->
		<Avatar src="/team/alice.png" alt="Alice" shape="square" size="lg" />
		<Avatar src="/team/alice.png" alt="Alice" shape="circle" size="lg" />
		<Avatar src="/team/alice.png" alt="Alice" shape="blob" size="lg" />
	</div>

	<!-- Custom class -->
	<Avatar fallback="Admin" class="ring-2 ring-primary" />
</div>
