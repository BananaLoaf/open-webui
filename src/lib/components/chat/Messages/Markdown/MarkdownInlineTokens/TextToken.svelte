<script lang="ts">
	import { settings } from '$lib/stores';
	import StreamingText from './StreamingText.svelte';

	export let token;
	export let done = true;

	$: raw = token?.raw ?? '';
</script>

<StreamingText text={raw} {done} enabled={$settings?.chatFadeStreamingText ?? true} />
