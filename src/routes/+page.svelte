<script lang="ts">
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';

	onMount(() => {
		goto('/planner');
	});
</script>

<div class="flex h-full items-center justify-center">
	<p class="text-[var(--color-text-secondary)]">Redirecting to Planner...</p>
</div>
