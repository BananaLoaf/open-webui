<script lang="ts">
	export let label: string;
	export let compact = false;
</script>

<div class="response-activity" class:compact role="status" aria-label={label}>
	<div class="visual" aria-hidden="true">
		<div class="motion">
			{#each [0, 1, 2, 3, 4, 5] as position}
				<span class="particle" style={`--index: ${position}`}></span>
				<span class="particle back" style={`--index: ${position}`}></span>
			{/each}
		</div>
	</div>
	{#if !compact}
		<span class="label" aria-hidden="true">{label}</span>
	{/if}
</div>

<style>
	.response-activity {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		min-height: 2.75rem;
		width: fit-content;
		max-width: 100%;
	}

	.visual {
		position: relative;
		width: 68px;
		height: 44px;
		flex: none;
	}

	.motion {
		position: absolute;
		inset: 0;
		width: 68px;
		height: 44px;
	}

	.particle {
		position: absolute;
		left: calc(6px + var(--index) * 11px);
		top: 18px;
		width: 6px;
		height: 6px;
		border-radius: 50%;
		background: currentColor;
		transform: translateY(-12px);
		animation: wave 2.2s ease-in-out infinite;
		animation-delay: calc(var(--index) * -0.16s);
	}

	.back {
		transform: translateY(12px);
		animation-name: wave-back;
	}

	.label {
		font-size: 1rem;
		line-height: 1.5;
		color: transparent;
		background-image: linear-gradient(
			100deg,
			rgb(128 128 128 / 75%) 0%,
			rgb(128 128 128 / 75%) 42%,
			#bdbdbd 50%,
			rgb(128 128 128 / 75%) 58%,
			rgb(128 128 128 / 75%) 100%
		);
		background-size: 250% 100%;
		background-clip: text;
		-webkit-background-clip: text;
		animation: thinking-shimmer 2s linear infinite;
	}

	.compact {
		min-height: 1.875rem;
	}

	.compact .visual {
		width: 51px;
		height: 33px;
	}

	.compact .motion {
		transform: scale(0.75);
		transform-origin: top left;
	}

	@keyframes thinking-shimmer {
		from {
			background-position: 100% 0;
		}
		to {
			background-position: 0% 0;
		}
	}

	@keyframes wave {
		0%,
		100% {
			transform: translateY(-12px) scale(0.72);
			opacity: 0.38;
		}
		50% {
			transform: translateY(12px) scale(1.08);
			opacity: 1;
		}
	}

	@keyframes wave-back {
		0%,
		100% {
			transform: translateY(12px) scale(1.08);
			opacity: 1;
		}
		50% {
			transform: translateY(-12px) scale(0.72);
			opacity: 0.38;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.particle,
		.label {
			animation: none;
		}

		.label {
			color: #808080;
			background: none;
		}
	}
</style>
