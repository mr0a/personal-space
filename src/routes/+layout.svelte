<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import Sidebar from '$lib/components/layout/Sidebar.svelte';
	import TopNav from '$lib/components/layout/TopNav.svelte';
	import { page } from '$app/state';
	import { layoutState } from '$lib/store/layout.svelte';
	import { fade } from 'svelte/transition';

	let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<div
	class="flex min-h-screen bg-[var(--color-bg-primary)] text-[var(--color-text-primary)] antialiased"
>
	<Sidebar />
	<div class="flex h-screen min-w-0 flex-1 flex-col overflow-hidden transition-all duration-300 {layoutState.isSidebarExpanded ? 'md:ml-64' : 'md:ml-16'}">
		<TopNav />
		<main class="relative w-full flex-1 overflow-x-hidden overflow-y-auto p-6">
			{#key page.url.pathname}
				<div
					class="absolute top-0 left-0 h-full w-full p-6"
					in:fade={{ duration: 200, delay: 200 }}
					out:fade={{ duration: 200 }}
				>
					{@render children()}
				</div>
			{/key}
		</main>
	</div>
</div>
