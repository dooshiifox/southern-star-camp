<script lang="ts">
	import MapIcon from "~icons/feather/map";
</script>

<div class="header">
	<enhanced:img
		src="/static/white-horse-lookout.jpg?w=640;1080;1536;1920;2560;4096"
		alt="A group of approximately 25 people are standing in a lookout on top of a hill. In the background stretch the plains of Waimate."
		sizes="(max-width: 640px) 640px, (max-width: 1080px) 1080px, (max-width: 1536px) 1536px, (max-width: 1920px) 1920px, (max-width: 2560px) 2560px, 4096px"
	/>

	<div class="flex-row-for-bg-positioning">
		<div class="flat-bg-wrapper">
			<div class="flat-bg"></div>
		</div>
		<div class="content">
			<h2 class="text-text text-right">Time for your next adventure</h2>
			<p class="text-primary text-right">
				Join us for a summer camp experience!
			</p>
		</div>
	</div>

	<div class="location">
		<MapIcon class="text-text text-md" />
		<p class="text-text text-right text-md">
			<a
				href="https://www.gunnsbushcamp.co.nz/"
				target="_blank"
				rel="noopener noreferrer"
			>
				Gunns Bush Camp
			</a>
			<br />
			<span class="text-sm">Waimate</span>
		</p>
	</div>
</div>

<style>
	.header {
		height: 100vh;
		width: 100vw;
		position: relative;
		overflow: clip;
		isolation: isolate;

		picture,
		picture > img {
			position: absolute;
			inset: 0;
			object-fit: cover;
			object-position: 30% 50%;
			z-index: -1;
			width: 100%;
			height: 100%;
		}

		display: flex;
		flex-direction: column;
	}

	.flex-row-for-bg-positioning {
		display: flex;
		flex-direction: flex-row;
		justify-content: end;
		height: fit-content;
		isolation: isolate;
	}

	.flat-bg-wrapper {
		width: 0;
		position: relative;
		transform: skewY(8deg);
		transform-origin: bottom left;
		z-index: -1;
	}
	.flat-bg {
		background: var(--bg);
		position: absolute;
		top: -10000px;
		left: -1000dvw;
		right: -1000dvw;
		bottom: 0;

		@media screen and (width >= 640px) {
			bottom: 1rem;
		}
	}

	.content {
		padding: 0.75rem 1.5rem;
		width: fit-content;
		height: fit-content;
		position: relative;
		display: flex;
		flex-direction: column;
		align-items: end;
		gap: 0.5rem;

		@media screen and (width >= 640px) {
			padding: 1rem 2rem;
		}
	}

	.location {
		padding: 0.75rem 1.5rem;
		margin-top: auto;
		margin-left: auto;
		background: var(--bg);
		display: flex;
		flex-direction: row;
		align-items: center;
		gap: 1.5rem;

		@media screen and (width >= 640px) {
			gap: 2rem;
			padding: 1rem 2rem;
		}
	}
</style>
