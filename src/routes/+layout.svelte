<script lang="ts">
	import type { LayoutProps } from "./$types";
	import "../style.css";
	import Footer from "../lib/Footer.svelte";

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>Southern Star Camp</title>
</svelte:head>

<div class="root">
	<div>{@render children()}</div>

	<Footer />
</div>

<style>
	.root {
		display: flex;
		flex-direction: column;
		overflow: hidden;
		min-height: 100dvh;

		div {
			flex-grow: 1;
			display: flex;
			flex-direction: column;
		}
	}
</style>
