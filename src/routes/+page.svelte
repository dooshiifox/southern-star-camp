<script lang="ts">
	import Header from "./Header.svelte";
</script>

<Header />

<section class="what-are-we text-text">
	<h3>What are we?</h3>
	<div>
		<enhanced:img
			src="../../static/down-the-road.jpg"
			alt="A view down a street of Waimate. At the end is a large silo with a painting covering it."
		/>
		<p>
			This event is a camp for adults in the furry fandom and community. We
			enjoy dressing up in custom handmade costumes and socializing -- whether
			through shared meals, spending time in nature, dance, or crafts! Each
			person has their own animal persona that they identify with and we usually
			use these names during our events. The last Southern Star camp took place
			over a weekend in November, running from the evening of Friday 20th
			through to Monday 23rd, with three overnight stays and a ton of fun
			activities.
		</p>
	</div>
</section>

<style>
	.what-are-we :global {
		max-width: 60rem;
		margin-top: 3rem;
		margin-bottom: 8rem;
		padding-inline: 1rem;
		margin-inline: auto;
		text-align: justify;

		> h3 {
			grid-area: header;
			margin-bottom: 1rem;
		}
		> div {
			grid-area: text;
			display: flex;
			flex-direction: column;

			@media screen and (width >= 32rem) {
				display: block;
				> picture {
					margin-top: 0rem !important;
					margin-left: 2rem !important;
					margin-right: unset !important;
					margin-bottom: 1rem !important;
				}
			}

			> picture {
				order: 2;
				float: right;
				width: max(30%, 200px);
				margin-top: 2rem;
				margin-inline: auto;
			}
		}

		picture {
			position: relative;
			height: fit-content;
			overflow: clip;
			float: right;
			max-width: 300px;
			margin-inline: auto;

			&:before,
			&:after {
				content: "";
				position: absolute;
				width: 1.5rem;
				height: 1.5rem;
				background-image: linear-gradient(
					to bottom right,
					var(--bg) 20%,
					var(--text) 400%
				);
				clip-path: polygon(0 0, 100% 0, 0 100%);
			}
			&:before {
				top: -1px;
				left: -1px;
			}
			&:after {
				bottom: -1px;
				right: -1px;
				transform: rotate(180deg);
			}

			img {
				width: 100%;
				height: auto;
			}
		}
	}
</style>
