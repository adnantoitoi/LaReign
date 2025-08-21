<script>
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
    import LightSwitch from '$lib/assets/components/LightSwitch.svelte';
	import Icon from "@iconify/svelte";
    import Logo from '$lib/assets/Logo.svelte';
	import { fly } from 'svelte/transition';
	let { children } = $props();
	let sidenav = $state(false);
	let wWidth = $state();
</script>
<svelte:window bind:innerWidth={wWidth}></svelte:window>
<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>
{#if sidenav}
	<nav transition:fly={{x:-500, duration:500}} class="sidenav h-dvh {wWidth>1100 ? 'w-[30vw]' : 'w-full'} absolute left-0 bg-surface-100 dark:bg-surface-950 transition-all duration-300 ease-in-out border-r-1">
		<button onclick={()=>{sidenav = !sidenav}}><Icon icon='line-md:close-small' class="text-3xl m-6 hover:text-blue-950"/></button>
		<ul class="flex flex-col gap-4 p-6">
			<li class="text-lg font-medium hover:text-blue-950"><a href="/">Home</a></li>
			<li class="text-lg font-medium hover:text-blue-950"><a href="/products">Products</a></li>
			<li class="text-lg font-medium hover:text-blue-950"><a href="/about">About Us</a></li>
			<li class="text-lg font-medium hover:text-blue-950"><a href="/contact">Contact</a></li>
			<li class="text-lg font-medium hover:text-blue-950"><a href="/blog">Blog</a></li>
			<li class="text-lg font-medium hover:text-blue-950"><LightSwitch /></li>
	</nav>
{/if}

<nav class="flex items-center justify-between border-b-1 p-2 px-6">
	<div class="left flex items-center gap-2">
		<div class="flex items-center gap-2">
			<button onclick={()=>{sidenav = !sidenav}}><Icon icon="solar:hamburger-menu-linear" class='text-3xl hover:text-blue-950'/></button>
			<span class="font-medium text-sm hidden lg:block lg:mx-2">Menu</span>
		</div>
		<div class="flex items-center gap-2">
			<Icon icon="stash:search-light" class='text-3xl hover:text-blue-950 hidden md:block'/>
			<span class="font-medium text-sm hidden lg:block lg:mx-2">Search</span>
		</div>
	</div>
	<a href="/"><Logo classs="fill-black h-14 md:h-16 lg:h-20 dark:fill-white" /></a>
	<div class="right flex items-center gap-2">
		<div class="flex items-center gap-2">
			<Icon icon="bx:user" class='text-3xl hover:text-blue-950 hidden md:block'/>
			<span class="font-medium text-sm hidden lg:block lg:mx-2">Account</span>
		</div>
		<div class="flex items-center gap-2">
			<Icon icon="uil:cart" class='text-3xl hover:text-blue-950'/>
			<span class="font-medium text-sm hidden lg:block lg:mx-2">Cart</span>
		</div>
	</div>
</nav>
{@render children?.()}
