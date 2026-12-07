<script lang="ts">
	import Signup from "../lib/Signup.svelte";
	import Header from "./Header.svelte";
</script>

<Header />

<section class="what-are-we typical-section text-text">
	<h3>What are we?</h3>
	<div>
		<enhanced:img
			src="../../static/down-the-road.jpg"
			alt="A view down a street of Waimate. At the end is a large silo with a painting covering it."
			class="picture-book"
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

<div class="venue-and-location-wrapper">
	<section class="typical-section text-text">
		<h3>Waimate</h3>
		<div>
			<enhanced:img
				src="../../static/clocktower.jpg"
				alt="A view of the Waimate clocktower on a sunny day. Red flowers grow in a bush in the foreground. The main road is on the right."
				class="picture-book"
			/>
			<p>
				Waimate is a small town of 3,500 situated at the southern edge of
				Canterbury. Despite being a small place, it has all you'll need on a
				camping trip: a supermarket, a bakery, a doctors office and pharmacy, a
				gift shop, and takeaways and restaurants.
			</p>
			<p>
				If you want to learn more about Waimate, <a
					href="https://www.waimate.org.nz/"
					target="_blank"
					rel="noopener noreferrer"
				>
					they have a website
				</a> which lists some other fun activities in the township.
			</p>
		</div>

		<div class="float-left angle-rotate subsection">
			<enhanced:img
				src="../../static/intercity.jpg"
				alt="A bus"
				class="picture-book picture-book-rotate"
			/>

			<h4 class="text-md">Getting there</h4>
			<p>
				For those in Ōtautahi Christchurch or Ōtepoti Dunedin, the InterCity bus
				is one way to get to Waimate. The Waimate turnoff on State Highway 1 is
				a mere 15 minutes from the town center, and you can be picked up from
				there by asking on the signup form.
			</p>
			<p>
				Some people also drive to the event, so carpooling is common. You can
				ask about carpooling on the signup form, or ask around in the Telegram
				chat.
			</p>
		</div>

		<h3 class="gunns-bush">Gunns Bush Camp</h3>
		<div class="about-gunns-bush">
			<p>
				<a
					href="https://www.gunnsbushcamp.co.nz"
					target="_blank"
					rel="noopener noreferrer"
				>
					Gunns Bush Camp
				</a> is around 10 minutes from the town center by car. It's surrounded by
				trees, hills, and bush. It wouldn't be unexpected to see some native birds
				hanging in view!
			</p>
			<enhanced:img
				src="../../static/bunks.jpg"
				alt="A small room. On each side of the room are 2 bunk beds, for a total of 8 beds."
				class="picture-book"
			/>
			<p>
				The venue consists of a large main hall with a kitchen attached and two
				accomodation wings, each with their own communal bathrooms and showers.
				There are 12 rooms for sleeping, each holding 6, 8, or 13 beds,
				totalling 104 beds. All have a matress, but you <b>
					will need to bring pillows, linen, blankets, and/or sleeping bags with
					you.
				</b>
			</p>
			<p>
				For those with campervans or tents and who don't want to share a room,
				there are also powered and non-powered camping grounds. If you intend on
				using these, please inform us on the signup form. Note this does not
				come with access to the facilities. See
				<a
					href="https://www.gunnsbushcamp.co.nz/price-list"
					target="_blank"
					rel="noopener noreferrer"
				>
					the website
				</a> for more details.
			</p>
		</div>

		<div class="subsection">
			<h4 class="text-md">Catering</h4>
			<p>
				This is a catered event! Breakfast, lunch, and dinner will be prepared
				and provided on-site. This is reflected in the ticket price. You should
				probably bring your own snacks too, just in case you get a little
				peckish outside food time!
			</p>
		</div>
	</section>
</div>

<section class="signup-wrapper">
	<Signup />
</section>

<section class="history text-text text-body">
	<h3>November 2026</h3>
	<p>
		The last event, Southern Star Summer Camp, was held in November between
		Friday 20th and Monday 23rd. The ticket price was $190 + $10 deposit.
	</p>
	<a href="/gallery/2026/nov">Nov 2026 Gallery</a>
</section>

<style>
	.typical-section :global {
		max-width: 60rem;
		padding-inline: 1rem;
		margin-inline: auto;
		text-align: justify;

		p ~ p {
			margin-top: 1rem;
		}

		h3 {
			margin-bottom: 1rem;
		}
		h4 {
			margin-bottom: 1rem;
		}
		> div {
			grid-area: text;
			display: flex;
			flex-direction: column;

			> picture {
				order: 2;
				width: 30%;
				min-width: 200px;
				margin-top: 2rem;
				margin-inline: auto;
				height: fit-content;
				float: right;
			}

			&.float-left picture {
				float: left;
			}

			@media screen and (width >= 32rem) {
				display: block;

				> picture {
					margin-top: 0rem;
					margin-left: 2rem;
					margin-right: unset;
					margin-bottom: 1rem;
				}

				&.float-left > picture {
					margin-right: 2rem;
					margin-left: unset;
				}
			}
		}
	}

	.what-are-we {
		margin-top: 3rem;
		margin-bottom: 6rem;
	}

	.whats-on-offer {
		background: var(--primary);
		color: var(--bg);
		padding-top: 2rem;
		padding-bottom: 4rem;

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
					text-align: justify;
					padding: 1rem 1.5rem;
				}
			}
		}
	}

	.venue-and-location-wrapper {
		background: linear-gradient(
			to bottom,
			var(--bg) 0%,
			var(--bg-highlight) 100%
		);
		padding-top: 3rem;
		padding-bottom: 2rem;
	}

	.subsection :global {
		margin-top: 2rem;
		picture {
			margin-top: 1rem !important;
			width: 20% !important;
			min-width: 100px !important;
		}
	}

	.gunns-bush {
		margin-top: 3rem;
	}
	.about-gunns-bush :global picture {
		margin-top: 1rem !important;
	}

	.signup-wrapper {
		background: var(--bg-highlight);
		padding: 2rem 1rem;
	}
</style>
