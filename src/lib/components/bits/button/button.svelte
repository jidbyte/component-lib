<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Button as BitsButton, type ButtonRootProps } from 'bits-ui';
	import { cva, type VariantProps } from 'class-variance-authority';
	import { Loader } from '@lucide/svelte';
	import type { Snippet } from 'svelte';

	const buttonVariants = cva(
		'inline-flex gap-1.5 items-center justify-center font-medium p-2 rounded-md shadow-sm hover:shadow-md transition-all active:scale-[0.97] aria-disabled:pointer-events-none disabled:pointer-events-none disabled:opacity-60 cursor-pointer',
		{
			variants: {
				variant: {
					default: 'bg-primary text-surface hover:bg-primary/80',
					secondary: 'bg-secondary text-ink hover:bg-secondary/80',
					neutral: 'bg-tone text-surface hover:bg-ink/80',
					focus: 'bg-focus text-surface hover:bg-focus/80',
					slate: 'bg-ink text-surface hover:bg-ink/80',
					ghost: 'bg-none p-0 shadow-none hover:shadow-none inline-flex items-center justify-start',
					link: 'bg-none shadow-none hover:shadow-none text-primary hover:underline underline-offset-3',
					outline: 'bg-none border border-ink text-ink hover:border-primary hover:text-primary',
					destructive: 'bg-red-500 text-white hover:bg-red-600'
				},
				size: {
					default: 'h-10 px-4 text-base',
					sm: 'h-9 px-4 text-sm',
					lg: 'h-11 px-6 text-md',
					icon: 'h-10 w-10 p-2'
				},
				full: {
					true: 'w-full'
				},
				loading: {
					true: 'cursor-wait opacity-60 min-w-26'
				}
			},
			defaultVariants: {
				variant: 'default',
				size: 'default'
			}
		}
	);

	type ButtonProps = ButtonRootProps & {
		variant?: VariantProps<typeof buttonVariants>['variant'];
		size?: VariantProps<typeof buttonVariants>['size'];
		full?: boolean;
		loading?: boolean;
		children: Snippet;
	};

	let {
		variant,
		size,
		full = false,
		loading = false,
		class: className = '',
		children,
		ref = $bindable(null),
		disabled,
		...rest
	}: ButtonProps = $props();
</script>

<BitsButton.Root
	bind:ref
	{disabled}
	class={cn(buttonVariants({ variant, size, full, loading }), className)}
	{...rest}
>
	{#if loading}
		<Loader class="size-4.5 animate-spin" />
	{:else}
		{@render children()}
	{/if}
</BitsButton.Root>
