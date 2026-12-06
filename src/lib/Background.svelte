<script lang="ts">
</script>

<svg
	xmlns="http://www.w3.org/2000/svg"
	version="1.1"
	xmlns:xlink="http://www.w3.org/1999/xlink"
	opacity="1"
>
	<defs>
		<filter
			id="bg-noise"
			x="-20%"
			y="-20%"
			width="140%"
			height="140%"
			filterUnits="objectBoundingBox"
			primitiveUnits="userSpaceOnUse"
			color-interpolation-filters="linearRGB"
		>
			<feTurbulence
				type="fractalNoise"
				baseFrequency="0.05"
				numOctaves="4"
				seed="15"
				stitchTiles="stitch"
				x="0%"
				y="0%"
				width="100%"
				height="100%"
				result="turbulence"
			></feTurbulence>
			<feSpecularLighting
				surfaceScale="30"
				specularConstant="0.5"
				specularExponent="20"
				lighting-color="var(--bg-highlight)"
				x="0%"
				y="0%"
				width="100%"
				height="100%"
				in="turbulence"
				result="specularLighting"
			>
				<feDistantLight azimuth="3" elevation="83"></feDistantLight>
			</feSpecularLighting>
		</filter>
	</defs>
</svg>

<style>
	:global {
		body {
			background: var(--bg);
			filter: url("#bg-noise");
		}
	}

	svg {
		display: none;
	}
</style>
