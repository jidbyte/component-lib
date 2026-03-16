<script lang="ts">
	import Textarea from './textarea.svelte';

	let bio = $state('');
	let comment = $state('');
	let textareaRef = $state<HTMLTextAreaElement | null>(null);
</script>

<!-- Basic usage -->
<Textarea placeholder="Enter text..." />

<!-- Bound value -->
<Textarea bind:value={bio} placeholder="Tell us about yourself..." />

<!-- With ref binding -->
<Textarea rows={4} bind:ref={textareaRef} placeholder="Textarea with ref" />

<!-- Custom rows -->
<Textarea rows={8} placeholder="Larger textarea..." />

<!-- Disabled -->
<Textarea placeholder="Disabled textarea" disabled />

<!-- Invalid/error state -->
<Textarea aria-invalid="true" placeholder="Invalid textarea" />

<!-- Custom class -->
<Textarea class="resize-none" placeholder="Non-resizable textarea" />

<!-- All features combined -->
<Textarea
	bind:value={comment}
	bind:ref={textareaRef}
	rows={4}
	class="resize-none"
	placeholder="Leave a comment..."
	maxlength={500}
	required
/>
