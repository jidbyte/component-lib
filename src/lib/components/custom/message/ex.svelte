<script lang="ts">
	import Message from './message.svelte';
</script>

<!-- Default (invalid) -->
<Message>This field is required.</Message>

<!-- Success -->
<Message variant="success">Your changes have been saved successfully.</Message>

<!-- Error -->
<Message variant="error">Something went wrong. Please try again.</Message>

<!-- Warning -->
<Message variant="warning">Your session is about to expire in 5 minutes.</Message>

<!-- Info -->
<Message variant="info">A new version is available. Please refresh the page.</Message>

<!-- Custom class -->
<Message variant="success" class="rounded-lg">Custom rounded corners.</Message>

<!-- Multi-line content -->
<Message variant="error">
	<p>Failed to submit the form due to the following errors:</p>
	<ul class="mt-1 list-disc pl-4">
		<li>Email address is invalid</li>
		<li>Password must be at least 8 characters</li>
		<li>Phone number is required</li>
	</ul>
</Message>

<!-- Inline form validation -->
<div class="flex flex-col gap-1">
	<label for="email">Email</label>
	<input id="email" type="email" aria-invalid="true" />
	<Message>Please enter a valid email address.</Message>
</div>

<!-- Inside a form section -->
<div class="flex flex-col gap-4">
	<Message variant="info">Please fill out all required fields before submitting.</Message>

	<div class="flex flex-col gap-1">
		<label for="username">Username</label>
		<input id="username" type="text" aria-invalid="true" />
		<Message>Username is already taken.</Message>
	</div>

	<div class="flex flex-col gap-1">
		<label for="password">Password</label>
		<input id="password" type="password" />
		<Message variant="warning">
			Password strength: weak. Consider adding numbers and special characters.
		</Message>
	</div>
</div>

<!-- API response feedback -->
<div class="flex flex-col gap-2">
	<Message variant="success">
		<strong>Payment confirmed!</strong> Your order #1234 has been placed.
	</Message>

	<Message variant="error">
		<strong>Payment failed.</strong> Your card was declined. Please check your details or use a different
		card.
	</Message>
</div>
