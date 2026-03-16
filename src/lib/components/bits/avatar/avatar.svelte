<script lang="ts">
	import { cn } from '$lib/utils/common';
	import { Avatar } from 'bits-ui';

	interface Props {
		src?: string | null;
		alt?: string;
		fallback?: string;
		size?: 'sm' | 'md' | 'lg' | 'xl';
		shape?: 'circle' | 'square' | 'blob';
		class?: string;
	}

	let {
		src = null,
		alt = '',
		fallback = '',
		size = 'md',
		shape = 'circle',
		class: className = ''
	}: Props = $props();

	const getInitials = (text: string): string => {
		if (!text) return '?';
		const words = text.trim().split(/\s+/);
		return words.length === 1
			? words[0].charAt(0).toUpperCase()
			: (words[0].charAt(0) + words[words.length - 1].charAt(0)).toUpperCase();
	};

	const getColor = (text: string): string => {
		const colors = [
			'bg-gradient-to-br from-sky-500 to-blue-700',
			'bg-gradient-to-br from-purple-500 to-pink-700',
			'bg-gradient-to-br from-green-500 to-emerald-700',
			'bg-gradient-to-br from-orange-500 to-red-700',
			'bg-gradient-to-br from-indigo-500 to-purple-700',
			'bg-gradient-to-br from-cyan-500 to-teal-700',
			'bg-gradient-to-br from-rose-500 to-pink-700',
			'bg-gradient-to-br from-amber-500 to-orange-700'
		];
		let hash = 0;
		for (let i = 0; i < text.length; i++) hash = text.charCodeAt(i) + ((hash << 5) - hash);
		return colors[Math.abs(hash) % colors.length];
	};

	const sizeClasses = {
		sm: 'size-6 text-xs',
		md: 'size-8 text-sm',
		lg: 'size-10 text-base',
		xl: 'size-12 text-lg'
	};
	const shapeClasses = {
		circle: 'rounded-full',
		square: 'rounded-xs',
		blob: 'rounded-xl'
	};

	const initials = $derived(getInitials(fallback || alt));
	const color = $derived(getColor(fallback || alt || ''));
</script>

<Avatar.Root
	class={cn(
		'relative inline-flex items-center justify-center overflow-hidden font-semibold text-white',
		sizeClasses[size],
		shapeClasses[shape],
		color,
		className
	)}
>
	{#if src}
		<Avatar.Image {src} {alt} class="size-full rounded-[inherit] object-cover" />
	{/if}

	<Avatar.Fallback class="select-none">
		{initials}
	</Avatar.Fallback>
</Avatar.Root>
