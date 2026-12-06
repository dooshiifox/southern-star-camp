<script lang="ts">
	import type { LayoutProps } from "./$types";
	import "../style.css";
	import Background from "#lib/Background.svelte";

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>Southern Star Camp</title>
</svelte:head>

<Background />

{@render children()}
