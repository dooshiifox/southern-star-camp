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

<section class="whats-on-offer">
	<h3 class="text-xl">What do we have to offer?</h3>

	<div class="cards">
		<div class="card">
			<div>
				<enhanced:img
					src="../../static/bush-stream.JPG"
					alt="A stream runs down the center of the image. It is surrounded by bush at daylight."
				/>

				<div>
					<h4 class="text-md">Escape into Nature</h4>
					<p>With various tramping and bush walks nearby</p>
				</div>
			</div>
			<p>
				There’s no shortage of ways to stretch your legs - from native bush
				walks and hill climbs with big views, to short and easy trails across
				open farmland. Even the campsite has enjoyable bush to explore!
			</p>
		</div>

		<div class="card">
			<div>
				<enhanced:img
					src="../../static/plane-and-music.JPG"
					alt="A handmade remote-controlled plane and a guitar with a rainbow strap laying on the floor"
				/>

				<div>
					<h4 class="text-md">Get Creative</h4>
					<p>Enjoy a range of crafts and activities</p>
				</div>
			</div>
			<p>
				Music and zines! Digital and physical art! Bracelets and cardboard
				masks! Drones and remote-controlled planes? Bring your craft to camp,
				partake in something we set up, or just watch and make friends.
			</p>
		</div>

		<div class="card">
			<div>
				<enhanced:img
					src="../../static/party.JPG"
					alt="A handmade remote-controlled plane and a guitar with a rainbow strap laying on the floor"
				/>

				<div>
					<h4 class="text-md">Have Fun</h4>
					<p>Enjoy yourself with events and games</p>
				</div>
			</div>
			<p>
				During the last Summer camp we had a dance party with live DJing, a
				swimming pool trip, a dealers den, and a bonfire. We also had a lot of
				board games to play and large open fields on camp grounds to play on.
			</p>
		</div>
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
		}
	}

	.whats-on-offer {
		background: var(--primary);
		color: var(--bg);
		padding-block: 2rem;

		h3 {
			text-align: center;
		}

		.cards {
			display: flex;
			flex-direction: row;
			flex-wrap: wrap;
			justify-content: center;
			padding-top: 2rem;
			padding-inline: 1rem;
			gap: 2rem;

			.card {
				max-width: 36rem;
				@media screen and (width >= 64rem) {
					max-width: 24rem;
				}

				background: var(--green);
				color: var(--text);

				> div :global {
					position: relative;
					height: 20rem;
					isolation: isolate;
					overflow: clip;
					display: flex;
					flex-direction: column;
					justify-content: end;

					> picture,
					> img {
						position: absolute;
						inset: 0;
						object-fit: cover;
						width: 100%;
						height: 100%;
						z-index: -1;
					}

					> div {
						padding: 0.75rem 1.5rem;
						background-color: color-mix(
							in oklab,
							var(--green) 80%,
							transparent
						);
						backdrop-filter: blur(0.125rem) contrast(125%);
						color: var(--text);
						h4 {
							margin-bottom: 0.25rem;
						}
					}
				}
				> p {
					padding: 1rem 1.5rem;
				}
			}
		}
	}
</style>
