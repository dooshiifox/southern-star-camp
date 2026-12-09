<script lang="ts">
	import { resolve } from "$app/paths";
</script>

<section class="text-body">
	<h3>Past Events</h3>

	<div>
		<enhanced:img
			src="/static/gallery/summer2026/asset-poster.jpg"
			alt="A poster. Four furries sit around a fire. One, a warthog, points to the sky where a paw constellation and the southern cross can be seen."
			class="picture-book picture-book-rotate"
		/>
		<h4>November 2026</h4>
		<p>
			The most recent event, Southern Star Summer Camp, was held in November
			between Friday 20th and Monday 23rd. This was the first public Southern
			Star camp, as well as the first hosted at Gunns Bush. The ticket price was
			$190 + $10 deposit.
		</p>
		<p class="gallery">
			<a href={resolve("/gallery/2026/nov")}>Nov 2026 Gallery</a>
		</p>
	</div>

	<hr />

	<div>
		<enhanced:img
			src="/static/white-horse-jul-2026.jpg"
			alt="A group of seven people overlook Waimate from the top of a hill."
			class="picture-book white-horse-jul-2026"
		/>
		<h4>July 2026</h4>
		<p>
			An invite-only test run of the camp for just a few of the Ōtepoti furs,
			hosted at Atwill Park.
		</p>
	</div>
</section>

<style>
	section {
		background: var(--bg);
		color: var(--text);
		padding: 2rem 1rem 4rem;
		max-width: 60rem;
		margin-inline: auto;
		text-align: justify;
		> div {
			margin-top: 2rem;
			> h4 {
				margin-bottom: 1rem;
			}
			/* fix float extending into the next section. auto can cause scrollbars */
			overflow: hidden;

			.gallery {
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
		}
	}

	hr {
		color: var(--bg-highlight);
		border-width: 2px;
		margin-block: 2rem;
		@media screen and (width >= 1024px) {
			display: none;
		}
	}

	picture {
		margin-inline: auto;
		width: 100%;
		height: 100%;
		max-width: 24rem;
		margin-bottom: 1rem;

		@media screen and (width >= 1024px) {
			width: auto;
			height: auto;
			max-width: 20rem;
			max-height: 16rem;
			float: right;
			margin-left: 2rem;
			margin-bottom: 1rem;
		}
	}
	img {
		width: 100%;
		height: 100%;
		max-width: 24rem;

		@media screen and (width >= 1024px) {
			width: auto;
			height: auto;
			max-width: 20rem;
			max-height: 16rem;
		}
	}
</style>
