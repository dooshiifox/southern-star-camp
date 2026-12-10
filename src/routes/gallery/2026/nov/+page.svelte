<script lang="ts">
	import { resolve } from "$app/paths";
	import type { Picture } from "@sveltejs/enhanced-img";
	import { tick, untrack } from "svelte";
	import LeftIcon from "~icons/feather/arrow-left";
	import RightIcon from "~icons/feather/arrow-right";
	import { FILES } from "./Files.svelte";
	import { goto } from "$app/navigation";
	import { page } from "$app/state";

	const IMAGE_MODULES = import.meta.glob(
		"/static/gallery/summer2026/*.{jpg,jpeg,png,webp}",
		{
			eager: true,
			query: {
				enhanced: true,
				w: "400;1280;1920",
			},
		}
	);
	const IMAGE_MODULES_FILENAME = Object.fromEntries(
		Object.entries(IMAGE_MODULES).map(([path, module]) => [
			path.split("/").at(-1)!,
			module,
		])
	) as Record<string, { default: Picture }>;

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

	let state = $derived({
		open: page.state?.open ?? false,
		index: page.state?.index ?? 0,
	});

	function update_state(new_state: Partial<typeof state>) {
		state = {
			...state,
			...new_state,
		};
		goto(resolve("/gallery/2026/nov"), {
			shallow: true,
			persistState: true,
			state,
		});
	}

	function set_image_index(to: number) {
		const len = FILES.length;
		// euler mod
		const real_index = ((to % len) + len) % len;
		update_state({
			index: real_index,
		});
	}
	function onkeydown(e: KeyboardEvent) {
		if (!dialog.open) {
			return;
		}
		if (e.key === "ArrowLeft") {
			set_image_index(state.index - 1);
			e.preventDefault();
		}
		if (e.key === "ArrowRight") {
			set_image_index(state.index + 1);
			e.preventDefault();
		}
	}

	$effect(() => {
		const observer = new MutationObserver((events) => {
			for (const event of events) {
				if (event.attributeName === "open") {
					update_state({ open: dialog.open });
				}
			}
		});
		observer.observe(dialog, { attributes: true });
		return () => {
			observer.disconnect();
		};
	});
	$effect(() => {
		const asked_to_be_open = untrack(() => state.open);
		if (asked_to_be_open) {
			dialog.showModal();
		}
	});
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
	{let img = $derived(state.open && FILES[state.index])}

	{#if img}
		<div class="dialog-img">
			<button
				class="left-action"
				aria-label="Previous image"
				type="button"
				onclick={() => set_image_index(state.index - 1)}
			>
				<LeftIcon class="text-sm" />
			</button>
			<button
				class="right-action"
				aria-label="Next image"
				type="button"
				onclick={() => set_image_index(state.index + 1)}
			>
				<RightIcon class="text-sm" />
			</button>

			<div class="picture">
				<enhanced:img
					src={IMAGE_MODULES_FILENAME[img.file].default}
					alt={img.alt}
					loading="lazy"
				/>
			</div>
			{#if img.caption === ""}
				<!-- intentionally render nothing -->
			{:else if typeof img.caption === "string"}
				<div class="text text-text text-body">
					<p>
						{img.caption}
					</p>
				</div>
			{:else}
				<div class="text text-text text-body">
					{@render img.caption()}
				</div>
			{/if}
		</div>
	{/if}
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
		{let src = $derived(IMAGE_MODULES_FILENAME[file.file])}
		{#if src !== undefined}
			<button
				onclick={() => {
					set_image_index(i);
					tick().then(() => {
						dialog.showModal();
					});
				}}
				aria-label="Open image"
				type="button"
				class="img-big"
			>
				<enhanced:img
					src={IMAGE_MODULES_FILENAME[file.file].default}
					alt={file.alt}
					sizes="400px"
					loading="lazy"
				/>
			</button>

			<div class="img-small">
				<enhanced:img
					src={IMAGE_MODULES_FILENAME[file.file].default}
					alt={file.alt}
					sizes="640px"
					loading="lazy"
				/>

				{#if file.caption === ""}
					<!-- intentionally render nothing -->
				{:else if typeof file.caption === "string"}
					<div class="text text-text text-body">
						<p>
							{file.caption}
						</p>
					</div>
				{:else}
					<div class="text text-text text-body">
						{@render file.caption()}
					</div>
				{/if}
			</div>
		{/if}
	{/each}
</div>

<p class="remove-notice text-subtle text-sm text-center">
	If there are any more images you wish to see included, or if there is an image
	you wish to be removed, please contact @dooshii on Telegram or Discord.
</p>

<style>
	dialog {
		background: transparent;
		border: 0;
		padding: 0;
		/* https://css-tricks.com/prevent-a-page-from-scrolling-while-a-dialog-is-open/ */
		overscroll-behavior: contain;
		overflow: hidden;

		@media screen and (width < 1024px) {
			display: none !important;
		}

		&::backdrop {
			background: rgba(0, 0, 0, 0.75);
			backdrop-filter: blur(0.25rem);
		}

		.dialog-img {
			display: flex;
			flex-direction: column;
			align-items: center;
			gap: 1rem;
			height: calc(100dvh - 6rem);
			max-width: calc(100dvw - 6rem);
			max-height: calc(100dvh - 6rem);
			overflow: hidden;
			pointer-events: none;
			position: relative;
			* {
				pointer-events: auto;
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
			.picture :global {
				flex: 1 1 auto;
				overflow: hidden;
				height: auto;
				width: unset;
				max-width: calc(100% - 5rem);
				picture,
				img {
					height: 100%;
					width: 100%;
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
				text-align: center;
			}
		}
	}

	.header {
		padding: 3rem 2rem 4rem;
		background: var(--bg-highlight);
		width: 100%;
		max-width: 64rem;
		margin-inline: auto;
		p {
			margin-top: 1rem;
		}

		@media screen and (width >= 1024px) {
			div {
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

		.img-big :global {
			display: none;
			@media screen and (width >= 1024px) {
				display: block;
			}

			background: var(--bg-highlight);
			padding: 2px;
			border-radius: 2px;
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

		.img-small :global {
			display: block;
			@media screen and (width >= 1024px) {
				display: none;
			}

			.text {
				width: 100%;
				background-color: var(--bg-highlight);
				padding: 0.75rem 1.5rem;
				border-radius: 2px;
				text-align: center;
			}
		}
	}

	.remove-notice {
		max-width: 48rem;
		margin-inline: auto;
		padding: 2rem;
	}
</style>
