<script lang="ts">
	export let text = '';
	export let done = true;
	export let enabled = true;

	let previous = '';
	let wasStreaming = false;
	let settled = '';
	let nextId = 0;
	let fragments: { id: number; text: string; finished: boolean }[] = [];

	const update = (value: string, complete: boolean, animate: boolean) => {
		const finishingStream = wasStreaming;
		wasStreaming = !complete;

		// History, edits and Markdown corrections should appear without replaying the text.
		if (!animate || !value.startsWith(previous) || (complete && !finishingStream)) {
			settled = value;
			fragments = [];
			previous = value;
			return;
		}

		const added = value.slice(previous.length);
		previous = value;
		if (added) {
			fragments = [...fragments, { id: nextId++, text: added, finished: false }];
		}
	};

	const finish = (id: number) => {
		const fragment = fragments.find((fragment) => fragment.id === id);
		if (!fragment) return;
		fragment.finished = true;

		// Keep only fragments whose fade is still running, in their original order.
		let count = 0;
		while (fragments[count]?.finished) {
			settled += fragments[count].text;
			count++;
		}
		if (count) fragments = fragments.slice(count);
	};

	$: update(text, done, enabled);
</script>

{settled}{#each fragments as fragment (fragment.id)}<span
		class="fade-in-token"
		on:animationend={() => finish(fragment.id)}>{fragment.text}</span
	>{/each}
