<script lang="ts">
	import { CircleCheck, Dot } from '@lucide/svelte';
	import Badge from './badge.svelte';
</script>

<!-- Variants -->
<Badge>Default</Badge>
<Badge variant="primary">Primary</Badge>
<Badge variant="success">Success</Badge>
<Badge variant="warning">Warning</Badge>
<Badge variant="danger">Danger</Badge>
<Badge variant="secondary">secondary</Badge>

<!-- Sizes -->
<Badge size="sm">Small</Badge>
<Badge size="md">Medium</Badge>
<Badge size="lg">Large</Badge>

<!-- With icon -->
<Badge variant="success">
	<CircleCheck class="size-3" />
	Verified
</Badge>

<Badge>
	<span class="size-1.5 rounded-full bg-focus"></span>
	Active
</Badge>

<Badge>
	<span class="size-1.5 rounded-full bg-focus"></span>
	Active
</Badge>
