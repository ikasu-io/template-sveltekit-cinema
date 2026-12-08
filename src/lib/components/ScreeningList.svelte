<script lang="ts">
	import type { Screening } from '#lib/programme.ts';

	// One day's screenings as a listings board: time, title, screen, tags.
	let { screenings, showDate = false }: { screenings: Screening[]; showDate?: boolean } = $props();
</script>

{#if screenings.length}
	<ol class="board">
		{#each screenings as s (s.film.slug + s.date + s.time)}
			<li class="row" style:--film={s.film.colour}>
				<span class="time">{s.time}</span>
				<span class="what">
					<a href="/films/{s.film.slug}/">{s.film.title}</a>
					<span class="cert">{s.film.certificate}</span>
				</span>
				<span class="where">Screen {s.film.screen} · {s.film.runtime} min</span>
				<span class="tags">
					{#each s.tags as tag (tag)}
						<span class="tag">{tag}</span>
					{/each}
				</span>
			</li>
		{/each}
	</ol>
{:else}
	<p class="empty">No screenings this day{showDate ? '' : ' — the cinema is closed on Mondays'}.</p>
{/if}

<style>
	.board {
		border-top: 1px solid var(--line);
	}
	.row {
		position: relative;
		display: grid;
		grid-template-columns: 7rem minmax(0, 1fr) auto 11rem;
		align-items: center;
		gap: 0.5rem 2rem;
		padding-block: 1.4rem;
		border-bottom: 1px solid var(--line);
		transition: background-color 0.25s;
	}
	/* A sliver of the film's poster colour, wider on hover. */
	.row::before {
		content: '';
		position: absolute;
		left: 0;
		top: 1.4rem;
		bottom: 1.4rem;
		width: 3px;
		background: var(--film);
		filter: brightness(1.6) saturate(1.2);
		transition: width 0.3s;
	}
	.row:hover::before {
		width: 6px;
	}
	.time {
		padding-left: 1.25rem;
		font: 600 1.5rem/1 var(--display);
		font-variant-numeric: tabular-nums;
		color: var(--brass);
	}
	.what {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		min-width: 0;
	}
	.what a {
		color: var(--screen);
		text-decoration: none;
		font: 600 clamp(1.125rem, 2vw, 1.5rem) / 1.15 var(--display);
		letter-spacing: -0.01em;
	}
	.what a::after {
		content: '';
		position: absolute;
		inset: 0;
	}
	.row:hover .what a {
		color: var(--brass);
	}
	.cert {
		flex: none;
		display: grid;
		place-items: center;
		min-width: 1.9rem;
		height: 1.9rem;
		padding-inline: 0.3rem;
		border: 1px solid var(--line);
		border-radius: 999px;
		font: 600 0.625rem/1 var(--display);
		color: var(--muted);
	}
	.where {
		font-size: 0.9375rem;
		color: var(--muted);
		white-space: nowrap;
	}
	.tags {
		display: flex;
		gap: 0.35rem;
		justify-content: end;
	}
	.tag {
		padding: 0.35rem 0.6rem;
		border: 1px solid rgb(201 164 92 / 0.5);
		border-radius: 999px;
		font: 600 0.5625rem/1 var(--display);
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: var(--brass);
		white-space: nowrap;
	}
	.empty {
		padding: 2rem 0;
		border-block: 1px solid var(--line);
		font-style: italic;
		color: var(--muted);
	}
	@media (max-width: 52rem) {
		.row {
			grid-template-columns: 5.5rem minmax(0, 1fr);
			gap: 0.4rem 1rem;
		}
		.time {
			grid-row: span 3;
			align-self: start;
			padding-left: 1rem;
			font-size: 1.25rem;
		}
		.where,
		.tags {
			grid-column: 2;
			justify-content: start;
		}
	}
</style>
