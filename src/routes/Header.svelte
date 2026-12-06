<div class="header">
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
</div>

<style>
	.header {
		height: 100vh;
		width: 100vw;
		background-image: url("/white-horse-lookout.jpg");
		background-size: cover;
		background-position: 30% 50%;
		overflow: clip;
	}

	.flex-row-for-bg-positioning {
		display: flex;
		flex-direction: flex-row;
		justify-content: end;
		height: fit-content;
		isolation: isolate;
	}

	.flat-bg-wrapper {
		width: 10px;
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
		bottom: 1rem;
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
</style>
