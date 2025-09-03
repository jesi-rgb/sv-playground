<script lang="ts">
	import { onMount } from 'svelte';

	interface Props {
		radius?: number;
		scale?: number;
		displace?: number;
		frost?: number;
		saturation?: number;
		brightness?: number;
		border?: number;
		lightness?: number;
		alpha?: number;
		blur?: number;
		backgroundBlur?: number;
		blend?: string;
		xChannel?: 'R' | 'G' | 'B';
		yChannel?: 'R' | 'G' | 'B';
		chromaticAberration?: {
			red?: number;
			green?: number;
			blue?: number;
		};
		performance?: boolean;
		children?: any;
		class?: string;
		style?: string;
	}

	let {
		radius = 16,
		scale = -50,
		displace = 0.2,
		frost = 0.05,
		saturation = 1.5,
		brightness = 1.2,
		border = 0.15,
		lightness = 50,
		alpha = 0.93,
		blur = 4,
		backgroundBlur = 1,
		blend = 'difference',
		xChannel = 'R',
		yChannel = 'G',
		chromaticAberration = { red: 0, green: 2, blue: 5 },
		performance = false,
		children,
		class: className = '',
		style = ''
	}: Props = $props();

	let displacementDataUri = $state('');
	let dimensions = $state({ width: 300, height: 200 });
	let browserInfo = $state({ isChromium: false, isFirefox: false, isSafari: false });
	let containerRef: HTMLDivElement | null = $state(null);
	let canvasRef: HTMLCanvasElement | null = $state(null);
	let canvasDataUri = $state('');
	let filterId = `asimov-glass-${Math.random().toString(36).substring(2, 11)}`;

	const getBrowserInfo = () => {
		if (typeof window === 'undefined')
			return { isChromium: false, isFirefox: false, isSafari: false };

		const userAgent = window.navigator.userAgent;
		const isChromium = /Chrome|Chromium|Edge/.test(userAgent);
		const isFirefox = /Firefox/.test(userAgent);
		const isSafari = /Safari/.test(userAgent) && !/Chrome/.test(userAgent);

		return { isChromium, isFirefox, isSafari };
	};

	const updateDimensions = () => {
		if (containerRef) {
			const rect = containerRef.getBoundingClientRect();
			dimensions = { width: rect.width, height: rect.height };
		}
	};

	onMount(() => {
		browserInfo = getBrowserInfo();
		updateDimensions();

		const resizeObserver = new ResizeObserver(updateDimensions);
		if (containerRef) {
			resizeObserver.observe(containerRef);
		}

		return () => resizeObserver.disconnect();
	});

	$effect(() => {
		if (!browserInfo.isChromium) return;

		const { width, height } = dimensions;
		const borderSize = border;

		const svgContent = `
<svg viewBox="0 0 ${width} ${height}" xmlns="http://www.w3.org/2000/svg">
<defs>
<linearGradient id="red-${filterId}" x1="100%" y1="0%" x2="0%" y2="0%">
<stop offset="0%" stop-color="#0000"/>
<stop offset="100%" stop-color="red"/>
</linearGradient>
<linearGradient id="blue-${filterId}" x1="0%" y1="0%" x2="0%" y2="100%">
<stop offset="0%" stop-color="#0000"/>
<stop offset="100%" stop-color="blue"/>
</linearGradient>
</defs>
<rect x="0" y="0" width="${width}" height="${height}" fill="black"></rect>
<rect x="0" y="0" width="${width}" height="${height}" rx="${radius}" fill="url(#red-${filterId})" />
<rect x="0" y="0" width="${width}" height="${height}" rx="${radius}" fill="url(#blue-${filterId})" style="mix-blend-mode: ${blend}" />
<rect x="${borderSize}" y="${borderSize}" width="${width - borderSize * 2}" height="${height - borderSize * 2}" rx="${Math.max(0, radius - borderSize)}" fill="hsl(0 0% ${lightness}% / ${alpha})" style="filter:blur(${blur}px)" />
</svg>
`;

		const encoded = encodeURIComponent(svgContent);
		displacementDataUri = `data:image/svg+xml,${encoded}`;
	});

	const createDisplacementMap = (width: number, height: number) => {
		const canvas = document.createElement('canvas');
		canvas.width = width;
		canvas.height = height;
		const ctx = canvas.getContext('2d');
		if (!ctx) return '';

		const gradient = ctx.createLinearGradient(0, 0, width, height);
		gradient.addColorStop(0, '#ff0000');
		gradient.addColorStop(1, '#0000ff');

		ctx.fillStyle = gradient;
		ctx.fillRect(0, 0, width, height);

		return canvas;
	};

	const captureBackground = (): HTMLCanvasElement => {
		const { width, height } = dimensions;

		const canvas = document.createElement('canvas');
		canvas.width = width;
		canvas.height = height;
		const ctx = canvas.getContext('2d')!;

		// Create a backdrop that will be distorted - matching what Chrome's backdrop-filter sees
		const gradient = ctx.createLinearGradient(0, 0, width, height);
		gradient.addColorStop(0, 'rgba(255, 255, 255, 0.8)');
		gradient.addColorStop(0.5, 'rgba(200, 200, 255, 0.6)');
		gradient.addColorStop(1, 'rgba(255, 255, 255, 0.9)');

		// ctx.fillStyle = gradient;
		ctx.fillRect(0, 0, width, height);

		// Add subtle noise texture
		const imageData = ctx.getImageData(0, 0, width, height);
		const data = imageData.data;

		for (let i = 0; i < data.length; i += 4) {
			const noise = (Math.random() - 0.5) * 20;
			data[i] = Math.max(0, Math.min(255, data[i] + noise));
			data[i + 1] = Math.max(0, Math.min(255, data[i + 1] + noise));
			data[i + 2] = Math.max(0, Math.min(255, data[i + 2] + noise));
		}

		ctx.putImageData(imageData, 0, 0);
		return canvas;
	};

	const applyCanvasDisplacement = () => {
		if (!canvasRef || !containerRef || !browserInfo.isFirefox) return;

		const { width, height } = dimensions;
		if (width <= 0 || height <= 0) return;

		canvasRef.width = width;
		canvasRef.height = height;

		const ctx = canvasRef.getContext('2d');
		if (!ctx) return;

		const displacementCanvas = createDisplacementMap(width, height);
		const displacementCtx = displacementCanvas.getContext('2d');
		if (!displacementCtx) return;

		const displacementData = displacementCtx.getImageData(0, 0, width, height);
		const displacementPixels = displacementData.data;

		const backgroundCanvas = captureBackground();
		const backgroundData = backgroundCanvas.getContext('2d')!.getImageData(0, 0, width, height);
		const sourcePixels = backgroundData.data;

		const outputData = ctx.createImageData(width, height);
		const outputPixels = outputData.data;

		// Scale factor to match the SVG displacement effect
		const scaleValue = Math.abs(scale) * 0.3;

		for (let y = 0; y < height; y++) {
			for (let x = 0; x < width; x++) {
				const index = (y * width + x) * 4;

				// Use red channel for X displacement, blue for Y (matching Chrome's SVG)
				const displaceX = ((displacementPixels[index] - 128) / 128) * scaleValue;
				const displaceY = ((displacementPixels[index + 2] - 128) / 128) * scaleValue;

				let srcX = Math.round(x + displaceX);
				let srcY = Math.round(y + displaceY);

				// Clamp to bounds
				srcX = Math.max(0, Math.min(width - 1, srcX));
				srcY = Math.max(0, Math.min(height - 1, srcY));

				const srcIndex = (srcY * width + srcX) * 4;

				outputPixels[index] = sourcePixels[srcIndex];
				outputPixels[index + 1] = sourcePixels[srcIndex + 1];
				outputPixels[index + 2] = sourcePixels[srcIndex + 2];
				outputPixels[index + 3] = sourcePixels[srcIndex + 3];
			}
		}

		ctx.putImageData(outputData, 0, 0);
		canvasDataUri = canvasRef.toDataURL();
	};

	$effect(() => {
		if (browserInfo.isFirefox && canvasRef && dimensions.width > 0 && dimensions.height > 0) {
			applyCanvasDisplacement();
		}
	});
</script>

{#if browserInfo.isFirefox}
	<div bind:this={containerRef} class={className} {style}>
		<!-- Canvas for displacement effect (hidden) -->
		<canvas
			bind:this={canvasRef}
			class="pointer-events-none absolute inset-0 opacity-0"
			style="z-index: 0;"
		></canvas>

		<!-- Main glass effect layer -->
		<div
			class="relative h-full w-full overflow-hidden"
			style="
			border-radius: {radius}px;
			backdrop-filter: blur({backgroundBlur}px) brightness({brightness}) saturate({saturation});
			background: hsl(0 0% {lightness}% / {alpha});
			box-shadow: 
				0 0 2px 1px rgba(0, 0, 0, 0.15) inset,
				0 0 10px 4px rgba(0, 0, 0, 0.1) inset,
				0px 4px 16px rgba(17, 17, 26, 0.05),
				0px 8px 24px rgba(17, 17, 26, 0.05),
				0px 16px 56px rgba(17, 17, 26, 0.05);
			"
		>
			<!-- Distortion overlay using canvas -->
			{#if canvasDataUri}
				<div
					class="pointer-events-none absolute inset-0"
					style="
					opacity: 0.6;
					background-image: url('{canvasDataUri}');
					background-size: cover;
					background-position: center;
					mix-blend-mode: soft-light;
					border-radius: {radius}px;
					"
				></div>
			{/if}

			<!-- Frost effect -->
			<div
				class="pointer-events-none absolute inset-0"
				style="
				background: hsl(0 0% 100% / {frost});
				border-radius: {radius}px;
				mix-blend-mode: overlay;
				"
			></div>

			<!-- Content -->
			<div class="relative z-10 h-full w-full">
				{@render children?.()}
			</div>
		</div>
	</div>
{:else if browserInfo.isSafari}
	<div bind:this={containerRef} class={className} {style}>
		<!-- Element with content that will be displaced -->
		<div
			class="absolute inset-0 h-full w-full"
			style="
			border-radius: {radius}px;
			background: 
				filter: url(#{filterId}) brightness({brightness}) saturate({saturation});
			z-index: 1;
			"
		></div>

		<!-- Backdrop blur base -->
		<div
			class="absolute inset-0 h-full w-full"
			style="
			border-radius: {radius}px;
			backdrop-filter: blur({backgroundBlur}px);
			background: hsl(0 0% 100% / {frost});
			z-index: 2;
			mix-blend-mode: overlay;
			"
		></div>

		<!-- Content layer -->
		<div
			class="relative h-full w-full overflow-hidden"
			style="
			border-radius: {radius}px; 
			z-index: 3;
			box-shadow: 
				0 0 2px 1px rgba(0, 0, 0, 0.15) inset,
				0 0 10px 4px rgba(0, 0, 0, 0.1) inset;
			"
		>
			{@render children?.()}
		</div>

		<!-- SVG filter definition (same as Chromium) -->
		<svg class="pointer-events-none absolute inset-0 h-full w-full opacity-0">
			<defs>
				<filter id={filterId} color-interpolation-filters="sRGB">
					<feImage x="0" y="0" width="100%" height="100%" result="map" href={displacementDataUri} />

					<feDisplacementMap
						in="SourceGraphic"
						in2="map"
						{scale}
						xChannelSelector={xChannel}
						yChannelSelector={yChannel}
						result="output"
					/>
				</filter>
			</defs>
		</svg>
	</div>
{:else}
	<div bind:this={containerRef} class="relative {className}" {style}>
		<svg class="pointer-events-none absolute inset-0 h-full w-full">
			<defs>
				<filter id={filterId} color-interpolation-filters="sRGB">
					<feImage x="0" y="0" width="100%" height="100%" result="map" href={displacementDataUri} />

					{#if backgroundBlur > 0}
						<feGaussianBlur
							in="SourceGraphic"
							stdDeviation={backgroundBlur}
							result="blurredSource"
						/>
					{/if}

					{#if performance}
						<feDisplacementMap
							in={backgroundBlur > 0 ? 'blurredSource' : 'SourceGraphic'}
							in2="map"
							{scale}
							xChannelSelector={xChannel}
							yChannelSelector={yChannel}
							result="output"
						/>
					{:else}
						<feDisplacementMap
							in={backgroundBlur > 0 ? 'blurredSource' : 'SourceGraphic'}
							in2="map"
							scale={scale + (chromaticAberration.red ?? 0)}
							xChannelSelector={xChannel}
							yChannelSelector={yChannel}
							result="dispRed"
						/>
						<feColorMatrix
							in="dispRed"
							type="matrix"
							values="1 0 0 0 0
							0 0 0 0 0
							0 0 0 0 0
							0 0 0 1 0"
							result="red"
						/>

						<feDisplacementMap
							in={backgroundBlur > 0 ? 'blurredSource' : 'SourceGraphic'}
							in2="map"
							scale={scale + (chromaticAberration.green ?? 0)}
							xChannelSelector={xChannel}
							yChannelSelector={yChannel}
							result="dispGreen"
						/>
						<feColorMatrix
							in="dispGreen"
							type="matrix"
							values="0 0 0 0 0
							0 1 0 0 0
							0 0 0 0 0
							0 0 0 1 0"
							result="green"
						/>

						<feDisplacementMap
							in={backgroundBlur > 0 ? 'blurredSource' : 'SourceGraphic'}
							in2="map"
							scale={scale + (chromaticAberration.blue ?? 0)}
							xChannelSelector={xChannel}
							yChannelSelector={yChannel}
							result="dispBlue"
						/>
						<feColorMatrix
							in="dispBlue"
							type="matrix"
							values="0 0 0 0 0
							0 0 0 0 0
							0 0 1 0 0
							0 0 0 1 0"
							result="blue"
						/>

						<feBlend in="red" in2="green" mode="screen" result="rg" />
						<feBlend in="rg" in2="blue" mode="screen" result="output" />
					{/if}

					{#if displace > 0}
						<feGaussianBlur in="output" stdDeviation={displace} />
					{/if}
				</filter>
			</defs>
		</svg>

		<div
			class="h-full w-full overflow-hidden"
			style="
			border-radius: {radius}px;
			backdrop-filter: url(#{filterId}) brightness({brightness}) saturate({saturation});
			background: hsl(0 0% 100% / {frost});
			box-shadow: 
				0 0 2px 1px rgba(0, 0, 0, 0.15) inset,
				0 0 10px 4px rgba(0, 0, 0, 0.1) inset,
				0px 4px 16px rgba(17, 17, 26, 0.05),
				0px 8px 24px rgba(17, 17, 26, 0.05),
				0px 16px 56px rgba(17, 17, 26, 0.05);
			"
		>
			{@render children?.()}
		</div>
	</div>
{/if}
