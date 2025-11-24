<script lang="ts">
	import PaymentPlanList from './PaymentPlanList.svelte';
	// import ProjectInfo from './ProjectInfo.svelte';
	// import WalletsList from './WalletsList.svelte';

	interface ILauncherDataProps {
		title: string;
		subtitle: string;
		description: string;
	}

	let { title, subtitle, description }: ILauncherDataProps = $props();
</script>

<div class="flex w-full justify-center">
	<div
		class="my-[30px] flex max-w-[480px] flex-col items-center gap-8 rounded-4xl bg-block-background p-6"
	>
		<div class="flex flex-col items-center">
			<p class="text-[18px]/[22px] font-bold text-brand-pink-light">{title}</p>
			<h2 class="mb-4 text-[46px]/[56px] font-bold text-title-light">{subtitle}</h2>
			<div class="text-4/[28px] text-center text-description-dark">{description}</div>
		</div>
		<!-- <WalletsList /> -->
		<PaymentPlanList />
		<!-- <ProjectInfo /> -->
	</div>
</div>

<style>
</style>
