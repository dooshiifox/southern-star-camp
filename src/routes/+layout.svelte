<script lang="ts">
	import type { LayoutProps } from "./$types";
	import "../style.css";

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>Southern Star Camp</title>
</svelte:head>

{@render children()}
