<script lang="ts">
	import { page } from '$app/state';

	// Compute title based on route dynamically
	let title = $derived(() => {
		const path = page.url.pathname;
		if (path.includes('/planner')) return 'Smart Calendar';
		if (path.includes('/meal-planner')) return 'Meal Planner';
		if (path.includes('/goals')) return 'Goals & Pursuits';
		if (path.includes('/settings')) return 'Settings';
		return 'Dashboard';
	});
</script>

<header
	class="sticky top-0 z-40 flex h-14 items-center justify-between border-b border-[var(--color-border-color)] bg-[var(--color-bg-primary)] px-6"
>
	<div class="flex items-center gap-4 text-sm text-[var(--color-text-secondary)]">
		<span class="font-medium text-[var(--color-text-primary)]">{title()}</span>
	</div>
	<div class="flex items-center gap-6 text-sm text-[var(--color-text-secondary)]"></div>
</header>
