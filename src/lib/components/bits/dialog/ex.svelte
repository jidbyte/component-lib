<script lang="ts">
	import Dialog from './dialog.svelte';
	import DialogContent from './dialog-content.svelte';
	import DialogDescription from './dialog-description.svelte';
	import DialogHeader from './dialog-header.svelte';
	import DialogFooter from './dialog-footer.svelte';
	import DialogTitle from './dialog-title.svelte';
	import DialogTrigger from './dialog-trigger.svelte';
	import DialogModal from './dialog-modal.svelte';

	let confirmOpen = $state(false);
	let formOpen = $state(false);
	let termsOpen = $state(false);

	async function handleFormSubmit() {
		await new Promise((r) => setTimeout(r, 800));
		formOpen = false;
	}
</script>

<div class="flex min-h-screen max-w-md flex-col gap-8">
	<!-- ══════════════════════════════════════════════════════════
     EXAMPLE 1 — Basic info dialog
     ══════════════════════════════════════════════════════════ -->

	<Dialog>
		<DialogTrigger>
			<button
				class="border-border text-foreground inline-flex h-9 cursor-pointer items-center justify-center rounded-md border bg-transparent px-3.5 text-sm font-medium transition-colors hover:bg-muted"
			>
				Open Info Dialog
			</button>
		</DialogTrigger>

		<DialogModal>
			<DialogHeader>
				<DialogTitle>What is Bits UI?</DialogTitle>
				<DialogDescription>A headless component library for Svelte.</DialogDescription>
			</DialogHeader>

			<DialogContent>
				<p class="text-muted-foreground text-sm leading-relaxed">
					Bits UI provides unstyled primitives built on WAI-ARIA best practices. Pair it with your
					own styles for a production-ready component library without the lock-in.
				</p>
			</DialogContent>
		</DialogModal>
	</Dialog>

	<!-- ══════════════════════════════════════════════════════════
     EXAMPLE 2 — Confirmation / destructive dialog
     ══════════════════════════════════════════════════════════ -->

	<Dialog bind:open={confirmOpen} closeOnOutside={false} size="sm">
		<DialogTrigger>
			<button
				class="bg-destructive inline-flex h-9 cursor-pointer items-center justify-center rounded-md px-3.5 text-sm font-medium text-white transition-opacity hover:opacity-90"
			>
				Delete project
			</button>
		</DialogTrigger>

		<DialogModal>
			<DialogHeader>
				<DialogTitle>Delete project</DialogTitle>
				<DialogDescription>This action cannot be undone.</DialogDescription>
			</DialogHeader>

			<DialogContent>
				<p class="text-muted-foreground text-sm leading-relaxed">
					Are you sure you want to permanently delete <strong class="text-foreground font-semibold"
						>my-app</strong
					>? All associated data, deployments, and integrations will be removed immediately.
				</p>
			</DialogContent>

			<DialogFooter>
				<button
					class="border-border text-foreground inline-flex h-9 cursor-pointer items-center justify-center rounded-md border bg-transparent px-3.5 text-sm font-medium transition-colors hover:bg-muted"
					onclick={() => (confirmOpen = false)}
				>
					Cancel
				</button>
				<button
					class="bg-destructive inline-flex h-9 cursor-pointer items-center justify-center rounded-md px-3.5 text-sm font-medium text-white transition-opacity hover:opacity-90"
					onclick={() => {
						alert('Deleted!');
						confirmOpen = false;
					}}
				>
					Yes, delete
				</button>
			</DialogFooter>
		</DialogModal>
	</Dialog>

	<!-- ══════════════════════════════════════════════════════════
     EXAMPLE 3 — Form dialog with async submit
     ══════════════════════════════════════════════════════════ -->

	<Dialog bind:open={formOpen} size="md">
		<DialogTrigger>
			<button
				class="inline-flex h-9 cursor-pointer items-center justify-center rounded-md bg-secondary px-3.5 text-sm font-medium text-ink transition-opacity hover:opacity-90"
			>
				Invite member
			</button>
		</DialogTrigger>

		<DialogModal>
			<DialogHeader>
				<DialogTitle>Invite team member</DialogTitle>
				<DialogDescription>They'll receive an email to join your workspace.</DialogDescription>
			</DialogHeader>

			<DialogContent>
				<div class="flex flex-col gap-4">
					<label class="flex flex-col gap-1.5">
						<span class="text-foreground text-[0.8125rem] font-medium">Full name</span>
						<input
							class="border-border bg-background text-foreground placeholder:text-muted-foreground focus:ring-ring/30 focus:border-ring h-9 w-full rounded-md border px-3 text-sm transition-shadow outline-none focus:ring-2"
							type="text"
							placeholder="Ada Lovelace"
						/>
					</label>
					<label class="flex flex-col gap-1.5">
						<span class="text-foreground text-[0.8125rem] font-medium">Email address</span>
						<input
							class="border-border bg-background text-foreground placeholder:text-muted-foreground focus:ring-ring/30 focus:border-ring h-9 w-full rounded-md border px-3 text-sm transition-shadow outline-none focus:ring-2"
							type="email"
							placeholder="ada@example.com"
						/>
					</label>
					<label class="flex flex-col gap-1.5">
						<span class="text-foreground text-[0.8125rem] font-medium">Role</span>
						<select
							class="border-border bg-background text-foreground focus:ring-ring/30 focus:border-ring h-9 w-full cursor-pointer rounded-md border px-3 text-sm transition-shadow outline-none focus:ring-2"
						>
							<option>Member</option>
							<option>Admin</option>
							<option>Viewer</option>
						</select>
					</label>
				</div>
			</DialogContent>

			<DialogFooter>
				<button
					class="border-border text-foreground inline-flex h-9 cursor-pointer items-center justify-center rounded-md border bg-transparent px-3.5 text-sm font-medium transition-colors hover:bg-muted"
					onclick={() => (formOpen = false)}
				>
					Cancel
				</button>
				<button
					class="text-primary-foreground inline-flex h-9 cursor-pointer items-center justify-center rounded-md bg-primary px-3.5 text-sm font-medium transition-opacity hover:opacity-90"
					onclick={handleFormSubmit}
				>
					Send invite
				</button>
			</DialogFooter>
		</DialogModal>
	</Dialog>

	<!-- ══════════════════════════════════════════════════════════
     EXAMPLE 4 — Session warning (no X close button)
     ══════════════════════════════════════════════════════════ -->

	<Dialog showClose={false}>
		<DialogTrigger>
			<button
				class="border-border text-foreground inline-flex h-9 cursor-pointer items-center justify-center rounded-md border bg-transparent px-3.5 text-sm font-medium transition-colors hover:bg-muted"
			>
				Session Warning
			</button>
		</DialogTrigger>

		<DialogModal>
			<DialogHeader>
				<DialogTitle>Session expiring</DialogTitle>
			</DialogHeader>

			<DialogContent>
				<div class="flex items-start gap-3">
					<span class="shrink-0 text-xl leading-snug">⚠️</span>
					<p class="text-muted-foreground text-sm leading-relaxed">
						Your session will expire in <strong class="text-foreground font-semibold"
							>2 minutes</strong
						>. Save any unsaved work before you're logged out automatically.
					</p>
				</div>
			</DialogContent>

			<DialogFooter>
				<button
					class="text-primary-foreground inline-flex h-9 cursor-pointer items-center justify-center rounded-md bg-primary px-3.5 text-sm font-medium transition-opacity hover:opacity-90"
				>
					Stay logged in
				</button>
			</DialogFooter>
		</DialogModal>
	</Dialog>

	<!-- ══════════════════════════════════════════════════════════
     EXAMPLE 5 — Large scrollable content (Terms of Service)
     ══════════════════════════════════════════════════════════ -->

	<Dialog bind:open={termsOpen} closeOnOutside={false} size="lg">
		<DialogTrigger>
			<button
				class="border-border text-foreground inline-flex h-9 cursor-pointer items-center justify-center rounded-md border bg-transparent px-3.5 text-sm font-medium transition-colors hover:bg-muted"
			>
				View Terms
			</button>
		</DialogTrigger>

		<DialogModal>
			<DialogHeader>
				<DialogTitle>Terms of Service</DialogTitle>
				<DialogDescription>Please read carefully before continuing.</DialogDescription>
			</DialogHeader>

			<DialogContent>
				<div class="flex max-h-90 flex-col gap-2 overflow-y-auto pr-2">
					{#each Array(6) as _, i}
						<h4 class="text-foreground mt-3 text-sm font-semibold first:mt-0">
							Section {i + 1}. Lorem ipsum
						</h4>
						<p class="text-muted-foreground text-[0.8125rem] leading-relaxed">
							Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor
							incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
							exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
						</p>
					{/each}
				</div>
			</DialogContent>

			<DialogFooter>
				<button
					class="border-border text-foreground inline-flex h-9 cursor-pointer items-center justify-center rounded-md border bg-transparent px-3.5 text-sm font-medium transition-colors hover:bg-muted"
					onclick={() => (termsOpen = false)}
				>
					Decline
				</button>
				<button
					class="text-primary-foreground inline-flex h-9 cursor-pointer items-center justify-center rounded-md bg-primary px-3.5 text-sm font-medium transition-opacity hover:opacity-90"
					onclick={() => (termsOpen = false)}
				>
					Accept & continue
				</button>
			</DialogFooter>
		</DialogModal>
	</Dialog>
</div>
