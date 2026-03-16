<script lang="ts">
	import { Button } from '$lib/components/bits/button';
	import { cn } from '$lib/utils/common';
	import { CircleAlert, RefreshCw } from '@lucide/svelte';

	interface Props {
		class?: string;
		message?: string;
	}

	let {
		class: className = '',
		message = 'We encountered an unexpected error. Please refresh the page or contact support if the issue persists.'
	}: Props = $props();
</script>

<div
	class={cn(
		'flex h-screen items-center justify-center rounded-md bg-surface p-4 text-ink/80',
		className
	)}
>
	<div class="w-full max-w-md space-y-8 text-center">
		<div class="mb-6 flex items-center justify-center">
			<div class="rounded-full bg-red-100 p-4 dark:bg-red-900/60">
				<CircleAlert class="size-10 text-red-500 dark:text-red-300" />
			</div>
		</div>

		<h1 class="mb-4 text-2xl font-bold">Oops! Something went wrong</h1>

		<p class="mb-8 leading-relaxed">
			{message}
		</p>

		<Button
			variant="outline"
			class="inline-flex w-40 items-center gap-1.5"
			onclick={() => window.location.reload()}
		>
			<RefreshCw class="size-4" />
			Try Again
		</Button>
	</div>
</div>
