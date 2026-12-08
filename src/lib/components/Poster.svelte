<script lang="ts">
	import type { Film } from '#lib/data/films.ts';

	// A film poster drawn from the film's title and colour — no images of
	// films, so nothing to license and nothing to fake.
	let { film, size = 'small' }: { film: Film; size?: 'small' | 'large' } = $props();

	// Dark text on light posters, light text on dark ones.
	function isLight(hex: string): boolean {
		const [r, g, b] = [1, 3, 5].map((i) => parseInt(hex.slice(i, i + 2), 16) / 255);
		return 0.2126 * r + 0.7152 * g + 0.0722 * b > 0.5;
	}

	// The title as large as its longest word allows, so no word is broken.
	const longest = $derived(Math.max(...film.title.split(/\s+/).map((w) => w.length)));
	const titleSize = $derived(`${Math.min(11, 82 / (longest * 0.92)).toFixed(2)}cqi`);
</script>

<div
	class="poster {size}"
	class:light={isLight(film.colour)}
	style:--poster={film.colour}
	style:--title-size={titleSize}
	aria-hidden="true"
>
	<svg class="orbit" viewBox="0 0 200 300" preserveAspectRatio="none">
		<ellipse cx="100" cy="120" rx="140" ry="52" transform="rotate(-18 100 120)" />
		<circle cx="168" cy="72" r="7" />
	</svg>
	<span class="top">
		<span class="cert">{film.certificate}</span>
		<span class="house">The Orrery · Screen {film.screen}</span>
	</span>
	<span class="title">{film.title}</span>
	<span class="credit">A film by {film.director} · {film.country} {film.year}</span>
</div>

<style>
	.poster {
		position: relative;
		display: flex;
		flex-direction: column;
		justify-content: flex-end;
		aspect-ratio: 2 / 3;
		padding: 9% 8%;
		overflow: hidden;
		background:
			radial-gradient(circle at 78% 18%, rgb(255 255 255 / 0.22), transparent 42%),
			radial-gradient(circle at 10% 110%, rgb(0 0 0 / 0.45), transparent 55%),
			linear-gradient(165deg, var(--poster), color-mix(in oklab, var(--poster) 50%, black));
		color: var(--screen);
		container-type: inline-size;
		box-shadow: inset 0 0 0 1px rgb(255 255 255 / 0.08);
	}
	/* Film grain over the colour. */
	.poster::after {
		content: '';
		position: absolute;
		inset: 0;
		background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='140' height='140'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='140' height='140' filter='url(%23n)' opacity='0.5'/%3E%3C/svg%3E");
		mix-blend-mode: overlay;
		opacity: 0.35;
		pointer-events: none;
	}
	.poster.light {
		color: var(--night);
	}
	.orbit {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		fill: none;
		stroke: currentColor;
		stroke-width: 0.8;
		opacity: 0.4;
	}
	.orbit circle {
		fill: currentColor;
	}
	.top {
		position: absolute;
		top: 7%;
		left: 8%;
		right: 8%;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.5em;
	}
	.cert {
		display: grid;
		place-items: center;
		width: 2.3em;
		height: 2.3em;
		border: 1px solid currentColor;
		border-radius: 50%;
		font: 700 clamp(0.55rem, 5.5cqi, 0.95rem) / 1 var(--display);
	}
	.house {
		font: 600 clamp(0.42rem, 3.6cqi, 0.7rem) / 1.2 var(--display);
		letter-spacing: 0.14em;
		text-transform: uppercase;
		text-align: right;
		opacity: 0.8;
	}
	.title {
		position: relative;
		font: 800 var(--title-size) / 1.08 var(--display);
		text-transform: uppercase;
		letter-spacing: 0.01em;
				text-wrap: balance;
	}
	.credit {
		position: relative;
		margin-top: 0.9em;
		padding-top: 0.8em;
		border-top: 1px solid currentColor;
		font: italic 400 clamp(0.6rem, 5cqi, 1rem) / 1.3 var(--body);
		opacity: 0.85;
	}
</style>
