<script lang="ts">
	import { Star } from '@lucide/svelte';
	import Indicator from './indicator.svelte';
</script>

<!-- Basic badge indicator -->
<Indicator label="New" labelClass="badge badge-primary">
	<div class="grid h-32 w-32 place-items-center rounded bg-base-300">content</div>
</Indicator>

<!-- Notification count on button -->
<Indicator label="12" labelClass="badge badge-secondary">
	<button class="btn">Inbox</button>
</Indicator>

<!-- Status dot -->
<Indicator label="" labelClass="status status-success">
	<div class="grid h-32 w-32 place-items-center rounded bg-base-300">content</div>
</Indicator>

<!-- Placements -->
<Indicator label="↖︎" labelClass="badge" horizontal="start" vertical="top">
	<div class="grid h-32 w-32 place-items-center bg-base-300">Top Start</div>
</Indicator>

<Indicator label="↑" labelClass="badge" horizontal="center" vertical="top">
	<div class="grid h-32 w-32 place-items-center bg-base-300">Top Center</div>
</Indicator>

<Indicator label="●" labelClass="badge" horizontal="center" vertical="middle">
	<div class="grid h-32 w-32 place-items-center bg-base-300">Middle Center</div>
</Indicator>

<Indicator label="↙︎" labelClass="badge" horizontal="start" vertical="bottom">
	<div class="grid h-32 w-32 place-items-center bg-base-300">Bottom Start</div>
</Indicator>

<!-- On an input -->
<Indicator label="Required" labelClass="badge badge-error">
	<input type="text" placeholder="Your email address" class="input-bordered input" />
</Indicator>

<!-- Rich label snippet -->
{#snippet proLabel()}
	<span class="badge gap-1 badge-warning">
		<Star class="size-3" />
		Pro
	</span>
{/snippet}

<Indicator label={proLabel} horizontal="start" vertical="bottom">
	<img class="w-48 rounded-lg" src="/image.jpg" alt="preview" />
</Indicator>

<!-- On a card -->
{#snippet applyBtn()}
	<button class="btn btn-sm btn-primary">Apply</button>
{/snippet}

<Indicator label={applyBtn} horizontal="center" vertical="bottom">
	<div class="card border bg-base-100 shadow-sm">
		<div class="card-body">
			<h2 class="card-title">Job Title</h2>
			<p>Rerum reiciendis beatae tenetur excepturi</p>
		</div>
	</div>
</Indicator>
