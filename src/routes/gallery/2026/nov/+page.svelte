<script lang="ts">
	import { resolve } from "$app/paths";
	import type { Picture } from "@sveltejs/enhanced-img";
	import { tick, type Snippet } from "svelte";
	import LeftIcon from "~icons/feather/arrow-left";
	import RightIcon from "~icons/feather/arrow-right";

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

	let dialog: HTMLDialogElement;
	let image_index = $state(0);

	function set_image_index(to: number) {
		const len = FILES.length;
		// euler mod
		image_index = ((to % len) + len) % len;
	}

	function onkeydown(e: KeyboardEvent) {
		if (!dialog.open) {
			return;
		}
		if (e.key === "ArrowLeft") {
			set_image_index(image_index - 1);
			e.preventDefault();
		}
		if (e.key === "ArrowRight") {
			set_image_index(image_index + 1);
			e.preventDefault();
		}
	}
</script>

<svelte:window {onkeydown} />

<dialog
	id="gallery-dialog"
	bind:this={dialog}
	onmousedown={function (e) {
		if (e.target == dialog) {
			dialog.close();
		}
	}}
>
	{let img = $derived(FILES[image_index])}
	<button
		class="left-action"
		aria-label="Previous image"
		type="button"
		onclick={() => set_image_index(image_index - 1)}
	>
		<LeftIcon class="text-sm" />
	</button>
	<button
		class="right-action"
		aria-label="Next image"
		type="button"
		onclick={() => set_image_index(image_index + 1)}
	>
		<RightIcon class="text-sm" />
	</button>

	<div class="dialog-img">
		<div class="picture">
			<enhanced:img
				src={IMAGE_MODULES_FILENAME[img.file].default}
				alt={img.alt}
				loading="lazy"
			/>
		</div>
		<div class="text text-text">
			{#if img.caption === ""}
				<!-- intentionally render nothing -->
			{:else if typeof img.caption === "string"}
				<p>
					{img.caption}
				</p>
			{:else}
				{@render img.caption()}
			{/if}
		</div>
	</div>
</dialog>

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
	{#each FILES as file, i (file.file)}
		{#if file.file in IMAGE_MODULES_FILENAME}
			<button
				onclick={() => {
					image_index = i;
					tick().then(() => {
						dialog.showModal();
					});
				}}
				aria-label="Open image"
				type="button"
			>
				<enhanced:img
					src={IMAGE_MODULES_FILENAME[file.file].default}
					alt={file.alt}
					sizes="400px"
					loading="lazy"
				/>
			</button>
		{/if}
	{/each}
</div>

<style>
	dialog {
		background: transparent;
		border: 0;
		padding: 0;
		position: relative;
		/* https://css-tricks.com/prevent-a-page-from-scrolling-while-a-dialog-is-open/ */
		overscroll-behavior: contain;
		overflow: hidden;

		&::backdrop {
			background: rgba(0, 0, 0, 0.75);
			backdrop-filter: blur(0.25rem);
		}

		.left-action,
		.right-action {
			position: absolute;
			top: 50%;
			transform: translateY(-50%);
			width: 3rem;
			height: 3rem;
			display: grid;
			place-items: center;
			background: var(--bg-highlight);
			border: none;
			border-radius: 2px;
			color: var(--text);
			cursor: pointer;
			&:hover {
				background: var(--primary);
				color: var(--bg);
			}
		}
		.left-action {
			left: 1rem;
		}
		.right-action {
			right: 1rem;
		}

		.dialog-img {
			display: flex;
			flex-direction: column;
			gap: 1rem;
			height: calc(100dvh - 6rem);
			max-width: calc(100dvw - 6rem);
			max-height: calc(100dvh - 6rem);
			overflow: hidden;
			pointer-events: none;
			* {
				pointer-events: auto;
			}
			.picture :global {
				align-self: center;
				flex: 0 1 auto;
				overflow: hidden;
				height: auto;
				width: unset;
				max-width: calc(100% - 5rem);
				picture,
				img {
					height: 100%;
					width: unset;
					max-width: unset;
					max-height: 100%;
					object-fit: contain;
				}
			}
			.text {
				flex: 0 0 auto;
				background-color: var(--bg-highlight);
				padding: 1rem 2rem;
				border-radius: 2px;
			}
		}
	}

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

		button :global {
			background: var(--bg-highlight);
			padding: 2px;
			border-radius: 2px;
			display: block;
			color: inherit;
			text-align: left;
			border: none;
			cursor: pointer;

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

			&:hover {
				transform: scale(1.02);
			}
		}
	}
</style>
