<script lang="ts">
	import DropdownItem from './dropdown-item.svelte';
	import DropdownLabel from './dropdown-label.svelte';
	import DropdownContent from './dropdown-content.svelte';
	import DropdownSeparator from './dropdown-separator.svelte';
	import DropdownSubContent from './dropdown-sub-content.svelte';
	import DropdownSubTrigger from './dropdown-sub-trigger.svelte';
	import DropdownSub from './dropdown-sub.svelte';
	import DropdownTrigger from './dropdown-trigger.svelte';
	import Dropdown from './dropdown.svelte';

	let notifications = $state(true);
	let compactMode = $state(false);
	let theme = $state('system');
</script>

<!-- ══════════════════════════════════════════════════════════
     EXAMPLE 1 — Basic actions menu
     ══════════════════════════════════════════════════════════ -->

<Dropdown>
	<DropdownTrigger>
		<button
			class="border-border bg-background text-foreground inline-flex h-9 cursor-pointer items-center justify-center gap-1.5 rounded-md border px-3.5 text-sm font-medium transition-colors hover:bg-muted"
		>
			Options
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="14"
				height="14"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
			>
				<path d="m6 9 6 6 6-6" />
			</svg>
		</button>
	</DropdownTrigger>

	<DropdownContent>
		<DropdownLabel>My account</DropdownLabel>
		<DropdownSeparator />
		<DropdownItem>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="15"
				height="15"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				class="text-muted-foreground"
			>
				<circle cx="12" cy="8" r="4" /><path d="M20 21a8 8 0 0 0-16 0" />
			</svg>
			Profile
			<span class="text-muted-foreground ml-auto text-xs">⌘P</span>
		</DropdownItem>
		<DropdownItem>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="15"
				height="15"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				class="text-muted-foreground"
			>
				<rect x="2" y="5" width="20" height="14" rx="2" /><path d="M2 10h20" />
			</svg>
			Billing
			<span class="text-muted-foreground ml-auto text-xs">⌘B</span>
		</DropdownItem>
		<DropdownItem>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="15"
				height="15"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				class="text-muted-foreground"
			>
				<path
					d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"
				/>
				<circle cx="12" cy="12" r="3" />
			</svg>
			Settings
			<span class="text-muted-foreground ml-auto text-xs">⌘S</span>
		</DropdownItem>
		<DropdownSeparator />
		<DropdownItem destructive>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="15"
				height="15"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
			>
				<path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4" /><polyline
					points="16 17 21 12 16 7"
				/><line x1="21" y1="12" x2="9" y2="12" />
			</svg>
			Log out
		</DropdownItem>
	</DropdownContent>
</Dropdown>

<!-- ══════════════════════════════════════════════════════════
     EXAMPLE 2 — Checkbox items (toggleable preferences)
     ══════════════════════════════════════════════════════════ -->

<Dropdown>
	<DropdownTrigger>
		<button
			class="border-border bg-background text-foreground inline-flex h-9 cursor-pointer items-center justify-center gap-1.5 rounded-md border px-3.5 text-sm font-medium transition-colors hover:bg-muted"
		>
			View
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="14"
				height="14"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
			>
				<path d="m6 9 6 6 6-6" />
			</svg>
		</button>
	</DropdownTrigger>

	<DropdownContent>
		<DropdownLabel>Preferences</DropdownLabel>
		<DropdownSeparator />
		<!-- <DropdownCheckboxItem bind:checked={notifications}>
			{#snippet children({ checked })}
				<svg
					xmlns="http://www.w3.org/2000/svg"
					width="15"
					height="15"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					class="text-muted-foreground"
				>
					<path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9" /><path
						d="M10.3 21a1.94 1.94 0 0 0 3.4 0"
					/>
				</svg>
				Notifications
				<span class="ml-auto flex h-4 w-4 items-center justify-center">
					{#if checked}
						<svg
							xmlns="http://www.w3.org/2000/svg"
							width="13"
							height="13"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2.5"
							stroke-linecap="round"
							stroke-linejoin="round"
						>
							<polyline points="20 6 9 17 4 12" />
						</svg>
					{/if}
				</span>
			{/snippet}
		</DropdownCheckboxItem> -->
		<!-- <DropdownCheckboxItem bind:checked={compactMode}>
			{#snippet children({ checked })}
				<svg
					xmlns="http://www.w3.org/2000/svg"
					width="15"
					height="15"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					class="text-muted-foreground"
				>
					<rect x="3" y="3" width="18" height="18" rx="2" /><path d="M9 9h6M9 12h6M9 15h4" />
				</svg>
				Compact mode
				<span class="ml-auto flex h-4 w-4 items-center justify-center">
					{#if checked}
						<svg
							xmlns="http://www.w3.org/2000/svg"
							width="13"
							height="13"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2.5"
							stroke-linecap="round"
							stroke-linejoin="round"
						>
							<polyline points="20 6 9 17 4 12" />
						</svg>
					{/if}
				</span>
			{/snippet}
		</DropdownCheckboxItem> -->
	</DropdownContent>
</Dropdown>

<!-- ══════════════════════════════════════════════════════════
     EXAMPLE 3 — Nested submenu
     ══════════════════════════════════════════════════════════ -->

<Dropdown>
	<DropdownTrigger>
		<button
			class="border-border bg-background text-foreground inline-flex h-9 cursor-pointer items-center justify-center gap-1.5 rounded-md border px-3.5 text-sm font-medium transition-colors hover:bg-muted"
		>
			More
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="14"
				height="14"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
			>
				<path d="m6 9 6 6 6-6" />
			</svg>
		</button>
	</DropdownTrigger>

	<DropdownContent>
		<DropdownItem>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="15"
				height="15"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				class="text-muted-foreground"
			>
				<path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7" /><path
					d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"
				/>
			</svg>
			Edit
		</DropdownItem>
		<DropdownItem>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="15"
				height="15"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				class="text-muted-foreground"
			>
				<rect x="9" y="9" width="13" height="13" rx="2" /><path
					d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"
				/>
			</svg>
			Duplicate
		</DropdownItem>
		<DropdownSeparator />

		<!-- Submenu -->
		<DropdownSub>
			<DropdownSubTrigger>
				<svg
					xmlns="http://www.w3.org/2000/svg"
					width="15"
					height="15"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					class="text-muted-foreground"
				>
					<circle cx="18" cy="5" r="3" /><circle cx="6" cy="12" r="3" /><circle
						cx="18"
						cy="19"
						r="3"
					/>
					<line x1="8.59" y1="13.51" x2="15.42" y2="17.49" /><line
						x1="15.41"
						y1="6.51"
						x2="8.59"
						y2="10.49"
					/>
				</svg>
				Share
			</DropdownSubTrigger>
			<DropdownSubContent>
				<DropdownItem>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						width="15"
						height="15"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="text-muted-foreground"
					>
						<rect x="2" y="4" width="20" height="16" rx="2" /><path
							d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"
						/>
					</svg>
					Email link
				</DropdownItem>
				<DropdownItem>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						width="15"
						height="15"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="text-muted-foreground"
					>
						<path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71" /><path
							d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"
						/>
					</svg>
					Copy link
				</DropdownItem>
				<DropdownSeparator />
				<DropdownItem>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						width="15"
						height="15"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="text-muted-foreground"
					>
						<path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" /><polyline
							points="7 10 12 15 17 10"
						/><line x1="12" y1="15" x2="12" y2="3" />
					</svg>
					Export as PDF
				</DropdownItem>
			</DropdownSubContent>
		</DropdownSub>

		<DropdownSeparator />
		<DropdownItem destructive>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="15"
				height="15"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
			>
				<polyline points="3 6 5 6 21 6" /><path
					d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"
				/><path d="M10 11v6M14 11v6" /><path d="M9 6V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2" />
			</svg>
			Delete
		</DropdownItem>
	</DropdownContent>
</Dropdown>

<!-- ══════════════════════════════════════════════════════════
     EXAMPLE 4 — Icon-only trigger (kebab / dots menu)
     ══════════════════════════════════════════════════════════ -->

<Dropdown>
	<DropdownTrigger>
		<button
			class="border-border bg-background text-muted-foreground hover:text-foreground inline-flex h-8 w-8 cursor-pointer items-center justify-center rounded-md border transition-colors hover:bg-muted"
		>
			menu
		</button>
	</DropdownTrigger>

	<DropdownContent align="end">
		<DropdownItem>View details</DropdownItem>
		<DropdownItem>Edit</DropdownItem>
		<DropdownItem>Rename</DropdownItem>
		<DropdownSeparator />
		<DropdownItem>Move to folder</DropdownItem>
		<DropdownItem>Make a copy</DropdownItem>
		<DropdownSeparator />
		<DropdownItem destructive>Delete</DropdownItem>
	</DropdownContent>
</Dropdown>
