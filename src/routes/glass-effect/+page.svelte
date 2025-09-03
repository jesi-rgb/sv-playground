<script>
	import Glass from './GlassEffect.svelte';

	const pic = 'https://picsum.photos/seed/ayy/1000/700?random=1';
</script>

<img alt="shit" class="absolute top-0 left-0 w-full" src={pic} />

<Glass backgroundBlur={1} blend="difference" class="absolute top-0 left-0 z-10 h-39 w-full">
	<div class="flex h-39 items-center justify-center">hola</div>
</Glass>
