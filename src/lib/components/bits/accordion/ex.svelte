<script lang="ts">
	import Accordion from './accordion.svelte';

	const faqItems = [
		{
			value: '1',
			title: 'What is your return policy?',
			content: 'We offer a 30-day return policy on all items.'
		},
		{
			value: '2',
			title: 'How long does shipping take?',
			content: 'Standard shipping takes 3–5 business days.'
		},
		{
			value: '3',
			title: 'Do you offer support?',
			content: 'Yes, 24/7 via email and chat.',
			disabled: true
		}
	];

	let openItem = $state('1');
</script>

<!-- Basic single (default) -->
<Accordion items={faqItems} />

<!-- Pre-open an item -->
<Accordion items={faqItems} value="2" />

<!-- Controlled -->
<Accordion items={faqItems} bind:value={openItem} />

<!-- Multiple open at once -->
<Accordion items={faqItems} type="multiple" value={['1', '2']} />

<!-- Custom width -->
<Accordion items={faqItems} class="max-w-lg" />
