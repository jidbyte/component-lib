<script lang="ts">
	import { Tween } from 'svelte/motion';
	import { cubicInOut } from 'svelte/easing';
	import { onMount } from 'svelte';
	import Progress from './progress.svelte';

	const tween = new Tween(0, { duration: 800, easing: cubicInOut });
	onMount(() => {
		setTimeout(() => tween.set(72), 300);
	});
</script>

<!-- Basic -->
<Progress value={50} />

<!-- With label and value display -->
<Progress value={65} label="Uploading file..." showValue />

<!-- Animated from tween -->
<Progress value={tween.current} label="Processing..." showValue />

<!-- Sizes -->
<Progress value={40} size="sm" />
<Progress value={40} size="md" />
<Progress value={40} size="lg" />

<!-- Colors -->
<Progress value={80} color="success" label="Tests passed" showValue />
<Progress value={55} color="warning" label="Disk usage" showValue />
<Progress value={90} color="destructive" label="Memory" showValue />

<!-- Indeterminate (loading state) -->
<Progress value={null} label="Loading..." />

<!-- No animation -->
<Progress value={30} animated={false} />

<!-- Custom width -->
<Progress value={45} label="Storage" showValue class="max-w-sm" />
