<script lang="ts">
	import { cn } from '$lib/utils/common';

	type Style = 'spinner' | 'dots' | 'ring' | 'ball' | 'bars' | 'infinity';
	type Size = 'xs' | 'sm' | 'md' | 'lg' | 'xl';

	type LoaderProps = {
		style?: Style;
		size?: Size;
		class?: string;
	};

	let { style = 'spinner', size = 'md', class: className = '' }: LoaderProps = $props();
</script>

<span class={cn('loading', `loading-${style}`, `loading-${size}`, className)}></span>
