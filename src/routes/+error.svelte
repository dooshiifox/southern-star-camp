<script lang="ts">
	import { resolve } from "$app/paths";
	import { page } from "$app/state";
</script>

<div>
	<h2 class="text-xl text-text text-center">{page.status}</h2>
	<h3 class="text-text text-center">{page.error?.message ?? "???"}</h3>

	<p><a href={resolve("/")}>Back Home</a></p>
</div>

<style>
	div {
		padding-top: 4rem;
		padding-bottom: 6rem;
		flex-grow: 1;
		display: flex;
		flex-direction: column;
		justify-content: center;
	}

	p {
		margin-top: 1rem;
		text-align: center;
		a {
			display: inline-block;
			background: var(--primary);
			color: var(--bg);
			text-decoration: none;
			padding: 1rem 2rem;

			&:hover {
				color: var(--bg-highlight);
				background: var(--accent);
			}
		}
	}
</style>
