<script lang="ts">
	import type { LayoutProps } from "./$types";
	import "../style.css";
	import Footer from "../lib/Footer.svelte";

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>Southern Star Camp</title>
</svelte:head>

{@render children()}

<Footer />
