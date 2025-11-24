<script lang="ts">
	import { LAUNCHER_CONST } from '../const';

	import LinkButton from './UI/LinkButton.svelte';

	const { WALLETS } = LAUNCHER_CONST;
</script>

<div class="flex w-full flex-col items-center gap-3">
	{#each WALLETS as wallet}
		<LinkButton {...wallet} />
	{/each}
</div>
