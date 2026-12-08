<script lang="ts">
	import type { Film } from '#lib/data/films.ts';
	import Poster from './Poster.svelte';

	let { film, note = '' }: { film: Film; note?: string } = $props();
</script>

<a class="card" href="/films/{film.slug}/">
	<Poster {film} />
	<span class="meta">
		<span class="title">{film.title}</span>
		<span class="facts">{film.country} · {film.runtime} min · {film.certificate}</span>
		{#if note}<span class="note">{note}</span>{/if}
	</span>
</a>

<style>
	.card {
		display: grid;
		gap: 1rem;
		color: var(--screen);
		text-decoration: none;
	}
	.card :global(.poster) {
		transition:
			transform 0.5s cubic-bezier(0.2, 0.7, 0.2, 1),
			box-shadow 0.5s;
	}
	.card:hover :global(.poster) {
		transform: translateY(-6px) rotate(-1deg);
		box-shadow: 0 24px 40px -16px rgb(0 0 0 / 0.8);
	}
	.meta {
		display: grid;
		gap: 0.35rem;
	}
	.title {
		font: 600 1rem/1.2 var(--display);
		transition: color 0.2s;
	}
	.card:hover .title {
		color: var(--brass);
	}
	.facts {
		font-size: 0.875rem;
		color: var(--muted);
	}
	.note {
		font: 600 0.6875rem/1.3 var(--display);
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: var(--brass);
	}
</style>
