<script lang="ts">
	import { page } from '$app/state';
	import { layoutState } from '$lib/store/layout.svelte';

	function toggleSidebar() {
		layoutState.isSidebarExpanded = !layoutState.isSidebarExpanded;
	}
</script>

<nav
	class="fixed top-0 left-0 z-50 hidden h-full flex-col overflow-hidden border-r border-[var(--color-border-color)] bg-[var(--color-bg-secondary)] transition-all duration-300 md:flex {layoutState.isSidebarExpanded ? 'w-64' : 'w-16'}"
>
	<div class="flex h-full w-full flex-col gap-6 p-4 {layoutState.isSidebarExpanded ? 'items-start' : 'items-center'}">
		
		<button
			onclick={toggleSidebar}
			class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg text-[var(--color-text-secondary)] hover:bg-[var(--color-bg-tertiary)] hover:text-[var(--color-text-primary)] transition-colors"
			aria-label="Toggle Navigation"
		>
			<span class="material-symbols-outlined">{layoutState.isSidebarExpanded ? 'menu_open' : 'menu'}</span>
		</button>

		<ul class="flex w-full flex-col gap-4">
			<li>
				<a
					href="/planner"
					class="flex w-full items-center {layoutState.isSidebarExpanded ? 'gap-4' : 'gap-0 justify-center'} rounded-lg p-2 transition-colors {page.url.pathname.includes('/planner')
						? 'bg-[var(--color-accent-primary-transparent)] font-medium text-[var(--color-accent-primary)]'
						: 'text-[var(--color-text-secondary)] hover:bg-[var(--color-bg-tertiary)] hover:text-[var(--color-text-primary)]'}"
				>
					<span class="material-symbols-outlined shrink-0">calendar_month</span>
					<span class="whitespace-nowrap transition-opacity duration-200 {layoutState.isSidebarExpanded ? 'opacity-100 delay-100' : 'opacity-0 w-0 overflow-hidden'}">Smart Calendar</span>
				</a>
			</li>
			<li>
				<a
					href="/meal-planner"
					class="flex w-full items-center {layoutState.isSidebarExpanded ? 'gap-4' : 'gap-0 justify-center'} rounded-lg p-2 transition-colors {page.url.pathname.includes('/meal-planner')
						? 'bg-[var(--color-accent-primary-transparent)] font-medium text-[var(--color-accent-primary)]'
						: 'text-[var(--color-text-secondary)] hover:bg-[var(--color-bg-tertiary)] hover:text-[var(--color-text-primary)]'}"
				>
					<span class="material-symbols-outlined shrink-0">restaurant</span>
					<span class="whitespace-nowrap transition-opacity duration-200 {layoutState.isSidebarExpanded ? 'opacity-100 delay-100' : 'opacity-0 w-0 overflow-hidden'}">Meal Planner</span>
				</a>
			</li>
			<li>
				<a
					href="/goals"
					class="flex w-full items-center {layoutState.isSidebarExpanded ? 'gap-4' : 'gap-0 justify-center'} rounded-lg p-2 transition-colors {page.url.pathname.includes('/goals')
						? 'bg-[var(--color-accent-primary-transparent)] font-medium text-[var(--color-accent-primary)]'
						: 'text-[var(--color-text-secondary)] hover:bg-[var(--color-bg-tertiary)] hover:text-[var(--color-text-primary)]'}"
				>
					<span class="material-symbols-outlined shrink-0">flag</span>
					<span class="whitespace-nowrap transition-opacity duration-200 {layoutState.isSidebarExpanded ? 'opacity-100 delay-100' : 'opacity-0 w-0 overflow-hidden'}">Goals & Habits</span>
				</a>
			</li>
			<li class="mt-auto">
				<a
					href="/settings"
					class="flex w-full items-center {layoutState.isSidebarExpanded ? 'gap-4' : 'gap-0 justify-center'} rounded-lg p-2 transition-colors {page.url.pathname.includes('/settings')
						? 'bg-[var(--color-accent-primary-transparent)] font-medium text-[var(--color-accent-primary)]'
						: 'text-[var(--color-text-secondary)] hover:bg-[var(--color-bg-tertiary)] hover:text-[var(--color-text-primary)]'}"
				>
					<span class="material-symbols-outlined shrink-0">settings</span>
					<span class="whitespace-nowrap transition-opacity duration-200 {layoutState.isSidebarExpanded ? 'opacity-100 delay-100' : 'opacity-0 w-0 overflow-hidden'}">Settings</span>
				</a>
			</li>
		</ul>
	</div>
</nav>
