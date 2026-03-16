<script lang="ts">
	import { cn } from '$lib/utils/common';
	import type { Snippet } from 'svelte';

	type Variant = 'default' | 'primary' | 'secondary' | 'success' | 'warning' | 'danger';
	type Size = 'sm' | 'md' | 'lg';

	type BadgeProps = {
		variant?: Variant;
		size?: Size;
		class?: string;
		children: Snippet;
	};

	let { variant = 'default', size = 'md', class: className = '', children }: BadgeProps = $props();

	const variantClasses: Record<Variant, string> = {
		default: 'bg-none text-ink border-ink',
		primary:
			'bg-violet-100 border-violet-200 text-violet-800 dark:bg-violet-950/50 dark:border-violet-800 dark:text-violet-200',
		secondary:
			'bg-sky-100 border-sky-200 text-sky-800 dark:bg-sky-950/50 dark:border-sky-800 dark:text-sky-200',
		success:
			'bg-emerald-100 border-emerald-200 text-emerald-800 dark:bg-emerald-950/50 dark:border-emerald-800 dark:text-emerald-200',
		warning:
			'bg-yellow-100 border-yellow-200 text-yellow-800 dark:bg-yellow-950/50 dark:border-yellow-800 dark:text-yellow-200',
		danger:
			'bg-red-100 border-red-200 text-red-800 dark:bg-red-950/50 dark:border-red-800 dark:text-red-200'
	};

	const sizeClasses: Record<Size, string> = {
		sm: 'text-xs px-2 py-0.5',
		md: 'text-xs px-2.5 py-1',
		lg: 'text-sm px-3 py-1'
	};
</script>

<span
	class={cn(
		'inline-flex w-fit items-center gap-1 rounded-full border font-medium tracking-wide',
		variantClasses[variant],
		sizeClasses[size],
		className
	)}
>
	{@render children()}
</span>
