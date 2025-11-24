<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import { backgroundImage } from '../assets';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="relative flex min-h-screen w-full flex-col overflow-hidden bg-page-background-pink">
	<img
		class="pointer-events-none absolute -bottom-[490px] -left-[450px] h-full select-none"
		src={backgroundImage}
		alt=""
		style="max-width:none; max-height:none;"
	/>
	<img
		class=" pointer-events-none absolute -top-[100px] -right-[520px] h-full select-none"
		src={backgroundImage}
		alt=""
		style="max-width:none; max-height:none;"
	/>
	<div class="absolute inset-0 bg-page-background-pink/65 backdrop-blur-xs"></div>
	<header class="relative z-10 flex w-full items-center justify-between">
		<div class="flex">logo</div>
		<div class="flex">step counter</div>
		<div class="flex">profile</div>
	</header>
	<main class="relative z-10 flex min-h-[calc(100vh-800px)] flex-1 items-center justify-center">
		{@render children()}
	</main>
</div>
