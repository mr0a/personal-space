<script lang="ts">
	// Placeholder for Phase 4: Settings Module
</script>

<div class="mx-auto flex h-full max-w-2xl flex-col space-y-8 px-10 pt-10">
	<div>
		<h1 class="mb-2 text-3xl font-semibold">Settings</h1>
		<p class="text-[var(--color-text-secondary)]">
			Manage your appearance, active modules, and API connections.
		</p>
	</div>

	<!-- Theme Section Mockup -->
	<div
		class="rounded-xl border border-[var(--color-border-color)] bg-[var(--color-bg-secondary)] p-6"
	>
		<h2 class="mb-4 flex items-center gap-2 text-lg font-medium">
			<span class="material-symbols-outlined text-[var(--color-accent-primary)]">palette</span>
			Appearance
		</h2>
		<div class="flex items-center gap-4">
			<button
				class="h-10 w-10 rounded-full border-2 border-white bg-blue-500 ring-2 ring-blue-500/50"
				title="Light Blue Theme"
			></button>
			<button
				class="h-10 w-10 rounded-full border-2 border-transparent bg-yellow-400 transition-colors hover:border-white"
				title="Gold Theme"
			></button>
			<button
				class="h-10 w-10 rounded-full border-2 border-transparent bg-emerald-500 transition-colors hover:border-white"
				title="Emerald Theme"
			></button>
			<button
				class="h-10 w-10 rounded-full border-2 border-transparent bg-rose-500 transition-colors hover:border-white"
				title="Rose Theme"
			></button>
		</div>
	</div>
</div>
