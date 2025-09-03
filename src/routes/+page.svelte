<div
	class="from-base-100 to-base-200 min-h-screen bg-gradient-to-br p-8"
	style="background: linear-gradient(to bottom right, var(--color-base-100), var(--color-base-200));"
>
	<div class="mx-auto max-w-4xl">
		<h1 class="mb-2 text-4xl font-bold" style="color: var(--color-base-content);">
			SvelteKit Playground
		</h1>
		<p class="mb-12 opacity-70" style="color: var(--color-base-content);">
			Interactive demos and experiments
		</p>

		<div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
			<a href="/glass-effect" class="group block">
				<div
					class="transform rounded-xl border p-6 backdrop-blur-md transition-all duration-300 hover:-translate-y-2 hover:shadow-xl"
					style="background: color-mix(in srgb, var(--color-base-100) 80%, transparent); border-color: var(--color-base-300);"
				>
					<div class="mb-4 text-2xl">✨</div>
					<h2 class="mb-2 text-xl font-semibold" style="color: var(--color-base-content);">
						Glass Effect
					</h2>
					<p class="opacity-70" style="color: var(--color-base-content);">
						Beautiful glassmorphism UI components with backdrop blur effects
					</p>
				</div>
			</a>

			<a href="/scroll-interaction" class="group block">
				<div
					class="transform rounded-xl border p-6 backdrop-blur-md transition-all duration-300 hover:-translate-y-2 hover:shadow-xl"
					style="background: color-mix(in srgb, var(--color-base-100) 80%, transparent); border-color: var(--color-base-300);"
				>
					<div class="mb-4 text-2xl">📜</div>
					<h2 class="mb-2 text-xl font-semibold" style="color: var(--color-base-content);">
						Scroll Interaction
					</h2>
					<p class="opacity-70" style="color: var(--color-base-content);">
						Smooth scroll-based animations and interactive elements
					</p>
				</div>
			</a>
		</div>
	</div>
</div>
