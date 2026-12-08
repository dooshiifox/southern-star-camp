<script lang="ts">
	import { resolve } from "$app/paths";
	import type { Picture } from "@sveltejs/enhanced-img";
	import type { Snippet } from "svelte";

	const IMAGE_MODULES = import.meta.glob(
		"/static/gallery/summer2026/*.{jpg,jpeg,png,webp}",
		{
			eager: true,
			query: {
				enhanced: true,
				w: "200;400;640;1280;1920",
			},
		}
	);
	const IMAGE_MODULES_FILENAME = Object.fromEntries(
		Object.entries(IMAGE_MODULES).map(([path, module]) => [
			path.split("/").at(-1)!,
			module,
		])
	) as Record<string, { default: Picture }>;

	const FILES: ReadonlyArray<{
		file: string;
		alt: string;
		caption: string | Snippet;
	}> = [
		{
			file: "logo.png",
			alt: 'Digital art. A starry background with a constellation of a paw in the center. Around it are the words "Southern Star Summer Camp"',
			caption: "The wonderful logo drawn by @Razmus_star",
		},
		{
			file: "poster.jpg",
			alt: "Digital art. Four furries sit around a campfire. One, a warthog, points to the starry sky, where a constellation of a paw and the southern cross can be seen.",
			caption:
				"The poster for the Summer camp drawn by @Razmus_star. The horse is a reference to the Waimate White Horse",
		},
		{
			file: "sticker-color.png",
			alt: 'Digital art. A circular design. Around the outside are the the words "Southern Star Summer Camp". In the middle is a tree with a paw on it and "2026"',
			caption:
				"A sticker designed by @Razmus_star. Everyone attending camp got one!",
		},
		{
			file: "badge-camper.png",
			alt: 'A black and white badge. Swirling artwork covers the top two-thirds, while the bottom reads "Camper. Southern Star Summer Camp 2026"',
			caption:
				"The badge for all campers at the event. Everyone attending camp got one, but we weren't made to wear it.",
		},
		{
			file: "badge-staff.png",
			alt: 'A black and red badge. Swirling artwork covers the top two-thirds, while the bottom reads "Staff. Southern Star Summer Camp 2026"',
			caption:
				"The badge worn by all staff at the event. It was always easy to find someone who knew their stuff!",
		},
		{
			file: "logo-large.png",
			alt: "Digital art. A starry background with a constellation of a paw in the center.",
			caption: "A taller version of the logo drawn by @Razmus_star",
		},
	];

	// Warn about files that werent found
	{
		const all_files = new Set(FILES.map((file) => file.file));
		const all_image_modules = new Set(Object.keys(IMAGE_MODULES_FILENAME));
		const image_not_found = all_files.difference(all_image_modules);
		const alt_not_found = all_image_modules.difference(all_files);
		for (const inf of image_not_found) {
			console.warn(
				`File was specified in FILES but not found in directory: ${inf}`
			);
		}
		for (const anf of alt_not_found) {
			console.warn(
				`Image was found in directory but not found in FILES: ${anf}`
			);
		}
	}
</script>

<div class="header">
	<div>
		<h1 class="text-primary text-md">
			<a href={resolve("/")}>Southern Star Camp</a>
		</h1>
		<h2 class="text-text text-xl">November 2026 Gallery</h2>
		<p class="text-text">
			Browse through our favourite moments from the first Southern Star Summer
			Camp.
		</p>
	</div>
</div>

<div class="gallery">
	{#each FILES as file (file.file)}
		{#if file.file in IMAGE_MODULES_FILENAME}
			<div>
				<enhanced:img
					src={IMAGE_MODULES_FILENAME[file.file].default}
					alt={file.alt}
					sizes="400px"
					loading="lazy"
					class={[/* "picture-book", i % 2 == 0 && "picture-book-rotate" */]}
				/>
			</div>
		{/if}
	{/each}
</div>

<style>
	.header {
		padding: 3rem 6rem 4rem;
		background: var(--bg-highlight);
		p {
			margin-top: 1rem;
		}

		@media screen and (width >= 1024px) {
			div {
				width: 100%;
				max-width: 64rem;
				margin-inline: auto;
				text-align: center;
			}
		}
	}

	.gallery {
		width: 100%;
		max-width: 96rem;
		margin-inline: auto;
		display: flex;
		flex-wrap: wrap;
		padding: 2rem 1rem;
		flex-direction: row;
		align-items: center;
		justify-content: center;
		gap: 1rem;

		@media screen and (width >= 1024px) {
			padding: 2rem 4rem;
		}

		div :global {
			background: var(--bg-highlight);
			padding: 2px;
			border-radius: 2px;
			picture {
				max-height: 16rem;
				width: auto;
				max-width: unset;

				img {
					height: 100%;
					max-height: 16rem;
					width: auto;
					max-width: unset;
				}
			}
		}
	}
</style>
