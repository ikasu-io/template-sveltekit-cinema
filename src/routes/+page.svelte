<script lang="ts">
	import { onMount } from 'svelte';
	import { site } from '#lib/data/site.ts';
	import { regulars } from '#lib/data/events.ts';
	import { memberships } from '#lib/data/memberships.ts';
	import {
		addDays,
		comingSoon,
		formatDay,
		nowShowing,
		screeningsOn,
		today
	} from '#lib/programme.ts';
	import Photo from '#lib/components/Photo.svelte';
	import FilmCard from '#lib/components/FilmCard.svelte';
	import ScreeningList from '#lib/components/ScreeningList.svelte';
	import Logo from '#lib/components/Logo.svelte';

	// The page is built with the build day's programme; in the browser it
	// moves on to the visitor's today, so an older build still shows the
	// right week.
	let start = $state(today());
	const days = $derived(Array.from({ length: 7 }, (_, i) => addDays(start, i)));

	// Opens on the first day with a film (the cinema is closed on Mondays).
	function firstDayWithFilms(): number {
		return Math.max(0, days.findIndex((day) => screeningsOn(day).length > 0));
	}
	let chosen = $state(0);
	chosen = firstDayWithFilms();
	onMount(() => {
		start = today();
		chosen = firstDayWithFilms();
	});

	const screenings = $derived(screeningsOn(days[chosen]));
	const showing = $derived(nowShowing(start));
	const soon = $derived(comingSoon(start));
	const cheapest = memberships[0];

	// The strip at the foot of the hero: today's films, or the next day's
	// when the cinema is closed today.
	const next = $derived(firstDayWithFilms());
	const tonight = $derived(screeningsOn(days[next]).slice(0, 5));
	const tonightLabel = $derived(next === 0 ? 'Today' : formatDay(days[next]));

	const withPhoto = regulars.filter((r) => r.image);
	const withoutPhoto = regulars.filter((r) => !r.image);
	const dayNumber = (date: string) => Number(date.slice(8));
</script>

<svelte:head>
	<title>{site.name} — independent cinema in {site.address.town}</title>
	<meta
		name="description"
		content="Two-screen independent cinema in the old corn exchange in Halwick: new independent and international films, classics on 35mm, kids’ club and silent films with live piano."
	/>
	<link rel="canonical" href="{site.url}/" />
	<meta property="og:title" content={site.name} />
	<meta property="og:description" content={site.tagline} />
	{@html `<script type="application/ld+json">${JSON.stringify({
		'@context': 'https://schema.org',
		'@type': 'MovieTheater',
		name: site.name,
		url: site.url,
		telephone: site.phone,
		email: site.email,
		screenCount: 2,
		address: {
			'@type': 'PostalAddress',
			streetAddress: `${site.address.building}, ${site.address.street}`,
			addressLocality: site.address.town,
			addressCountry: 'GB'
		}
	})}</script>`}
</svelte:head>

<section class="hero">
	<Photo name="hero-auditorium" eager class="hero-photo" />
	<div class="container hero-text">
		<p class="eyebrow">Independent cinema · {site.address.town} · since 2011</p>
		<div class="mark">
			<span class="orbit" aria-hidden="true"><span class="planet"></span></span>
			<h1><span>The</span> <span>Orrery</span></h1>
		</div>
		<p class="lead">{site.tagline}</p>
		<p class="actions">
			<a class="button" href="#whats-on">What’s on this week <span aria-hidden="true">↓</span></a>
			<a class="button button-ghost" href="tel:{site.phone.replaceAll(' ', '')}">Book {site.phone}</a>
		</p>
	</div>
	{#if tonight.length}
		<div class="container tonight">
			<h2 class="tonight-label">{tonightLabel}</h2>
			<ol>
				{#each tonight as s (s.film.slug + s.time)}
					<li>
						<a href="/films/{s.film.slug}/">
							<span class="t-time">{s.time}</span>
							<span class="t-title">{s.film.title}</span>
							<span class="t-screen">Screen {s.film.screen}</span>
						</a>
					</li>
				{/each}
			</ol>
		</div>
	{/if}
</section>

<section id="whats-on" class="section container">
	<div class="week-head">
		<div>
			<p class="eyebrow">What’s on</p>
			<h2 class="section-title">This <em>week</em></h2>
		</div>
		<div class="days" role="tablist" aria-label="Choose a day">
			{#each days as day, i (day)}
				<button
					type="button"
					role="tab"
					aria-selected={chosen === i}
					class:active={chosen === i}
					class:closed={screeningsOn(day).length === 0}
					onclick={() => (chosen = i)}
				>
					<span class="dow">{i === 0 ? 'Today' : formatDay(day, 'short').split(' ')[0]}</span>
					<span class="num">{dayNumber(day)}</span>
				</button>
			{/each}
		</div>
	</div>
	<h3 class="day-heading">{formatDay(days[chosen])}</h3>
	<ScreeningList {screenings} />
	<p class="note">
		Tickets at the box office or on {site.phone}; see <a href="/visit/">all prices</a>.
	</p>
</section>

<section class="section container showing">
	<div class="split-head">
		<div>
			<p class="eyebrow">Now showing</p>
			<h2 class="section-title">On our <em>screens</em></h2>
		</div>
		<p class="count">{showing.length} films · 2 screens</p>
	</div>
	<ul class="films">
		{#each showing as film (film.slug)}
			<li><FilmCard {film} /></li>
		{/each}
	</ul>
</section>

{#if soon.length}
	<section class="section container soon">
		<p class="eyebrow">Coming soon</p>
		<h2 class="section-title">Still <em>to come</em></h2>
		<ul class="films">
			{#each soon as film (film.slug)}
				<li><FilmCard {film} note="From {formatDay(film.run.from)}" /></li>
			{/each}
		</ul>
	</section>
{/if}

<section class="section regulars-wrap">
	<div class="container">
		<p class="eyebrow">Every week, every month</p>
		<h2 class="section-title">The <em>regulars</em></h2>
		<ul class="regulars">
			{#each withPhoto as regular, i (regular.title)}
				<li class="regular photo" class:offset={i % 2 === 1}>
					<div class="frame">
						<Photo name={regular.image ?? ''} sizes="(min-width: 60rem) 38rem, 100vw" />
					</div>
					<p class="when">{regular.when}</p>
					<h3>{regular.title}</h3>
					<p class="text">{regular.text}</p>
				</li>
			{/each}
		</ul>
		<ul class="plain">
			{#each withoutPhoto as regular (regular.title)}
				<li>
					<p class="when">{regular.when}</p>
					<h3>{regular.title}</h3>
					<p class="text">{regular.text}</p>
				</li>
			{/each}
		</ul>
	</div>
</section>

<section class="member">
	<svg class="rings" viewBox="0 0 800 800" aria-hidden="true">
		<circle cx="400" cy="400" r="120" />
		<circle cx="400" cy="400" r="220" />
		<circle cx="400" cy="400" r="330" />
		<circle cx="400" cy="400" r="395" />
	</svg>
	<div class="container member-inner">
		<div>
			<p class="eyebrow">Membership</p>
			<h2 class="section-title">Keep the projector <em>running</em></h2>
			<p class="lead">
				From {`£${cheapest.price}`} a year: £8 tickets for every film, the programme a week early, and the
				knowledge that a 1958 projector keeps turning because of you.
			</p>
			<a class="button" href="/membership/">See membership</a>
		</div>
		<div class="card" aria-hidden="true">
			<div class="card-top">
				<Logo />
				<span>{site.name}</span>
			</div>
			<p class="card-level">{cheapest.name}</p>
			<div class="card-foot">
				<span>Member since 2011</span>
				<span>No. 0001</span>
			</div>
		</div>
	</div>
</section>

<section class="visit">
	<Photo name="facade-night" sizes="100vw" class="visit-photo" />
	<div class="container visit-inner">
		<div class="visit-card">
			<p class="eyebrow">Visit</p>
			<h2 class="section-title">On Market <em>Hill</em></h2>
			<p class="lead">
				In the old corn exchange, two minutes from the bus station. Step-free to both screens, with a
				hearing loop and a café-bar that opens an hour before the first film.
			</p>
			<dl class="hours">
				{#each site.boxOffice as row (row.days)}
					<div><dt>{row.days}</dt><dd>{row.hours}</dd></div>
				{/each}
			</dl>
			<a class="button button-ghost" href="/visit/">Prices, access, getting here</a>
		</div>
	</div>
</section>

<style>
	/* Hero: the auditorium under the header, the name with its orbit. */
	.hero {
		position: relative;
		display: grid;
		grid-template-rows: 1fr auto;
		min-height: min(100svh, 60rem);
		margin-top: -4.3rem;
		padding-top: 4.3rem;
		overflow: hidden;
		isolation: isolate;
	}
	.hero :global(.hero-photo) {
		position: absolute;
		inset: 0;
		z-index: -2;
		width: 100%;
		height: 100%;
		object-fit: cover;
		animation: settle 2.4s cubic-bezier(0.2, 0.7, 0.2, 1) both;
	}
	.hero::after {
		content: '';
		position: absolute;
		inset: 0;
		z-index: -1;
		background:
			radial-gradient(ellipse at 50% 42%, transparent 10%, rgb(16 14 18 / 0.6) 70%),
			linear-gradient(to top, var(--night) 4%, rgb(16 14 18 / 0.5) 45%, rgb(16 14 18 / 0.35));
	}
	@keyframes settle {
		from {
			transform: scale(1.08);
		}
	}
	.hero-text {
		display: grid;
		justify-items: center;
		align-content: center;
		text-align: center;
		padding-block: clamp(3rem, 8vh, 6rem) 3rem;
	}
	/* Room above and below the name so the tilted orbit never crosses the text around it. */
	.mark {
		position: relative;
		margin-block: clamp(3.25rem, 6.5vw, 6rem) clamp(3rem, 6vw, 5.5rem);
	}
	.hero h1 {
		position: relative;
		font-size: clamp(2.2rem, 8.2vw, 7.75rem);
		font-weight: 800;
		line-height: 1.08;
		letter-spacing: 0.02em;
		text-transform: uppercase;
	}
	.orbit {
		position: absolute;
		inset: -38% -7%;
		border: 1px solid rgb(201 164 92 / 0.7);
		border-radius: 50%;
		transform: rotate(-7deg);
		pointer-events: none;
	}
	.planet {
		position: absolute;
		width: 0.85rem;
		height: 0.85rem;
		border-radius: 50%;
		background: var(--screen);
		box-shadow: 0 0 18px 4px rgb(201 164 92 / 0.55);
		offset-path: ellipse(50% 50% at 50% 50%);
		offset-rotate: 0deg;
		offset-distance: 88%;
		animation: orbit 40s linear infinite;
	}
	@keyframes orbit {
		from {
			offset-distance: 88%;
		}
		to {
			offset-distance: 188%;
		}
	}
	.hero .lead {
		margin-top: 0;
		max-width: 30rem;
		color: var(--screen);
	}
	.actions {
		display: flex;
		flex-wrap: wrap;
		justify-content: center;
		gap: 0.75rem;
		margin-top: 2rem;
	}
	.tonight {
		display: grid;
		grid-template-columns: auto 1fr;
		align-items: center;
		gap: 2rem;
		padding-block: 1.25rem 2rem;
		border-top: 1px solid var(--line);
	}
	.tonight-label {
		font: 600 0.6875rem/1.3 var(--display);
		letter-spacing: 0.16em;
		text-transform: uppercase;
		color: var(--brass);
	}
	.tonight ol {
		display: flex;
		gap: 0;
		overflow-x: auto;
		scrollbar-width: none;
	}
	.tonight li {
		flex: 1 0 auto;
		border-left: 1px solid var(--line);
	}
	.tonight a {
		display: grid;
		gap: 0.3rem;
		padding: 0.25rem 1.5rem;
		color: var(--screen);
		text-decoration: none;
	}
	.t-time {
		font: 600 1.25rem/1 var(--display);
		font-variant-numeric: tabular-nums;
		color: var(--brass);
	}
	.t-title {
		font: 500 0.875rem/1.2 var(--display);
		white-space: nowrap;
	}
	.t-screen {
		font-size: 0.8125rem;
		color: var(--muted);
	}
	.tonight a:hover .t-title {
		color: var(--brass);
	}

	/* This week */
	.week-head,
	.split-head {
		display: flex;
		flex-wrap: wrap;
		align-items: end;
		justify-content: space-between;
		gap: 2rem;
	}
	.days {
		display: flex;
		overflow-x: auto;
		scrollbar-width: none;
		border-bottom: 1px solid var(--line);
	}
	.days button {
		display: grid;
		justify-items: center;
		gap: 0.4rem;
		min-width: 4.5rem;
		padding: 0.6rem 0.75rem 0.9rem;
		border: 0;
		border-bottom: 2px solid transparent;
		margin-bottom: -1px;
		background: transparent;
		color: var(--muted);
		cursor: pointer;
		transition:
			color 0.2s,
			border-color 0.2s;
	}
	.days button:hover {
		color: var(--screen);
	}
	.days button.active {
		color: var(--screen);
		border-bottom-color: var(--brass);
	}
	.days button.closed .num {
		opacity: 0.45;
	}
	.dow {
		font: 600 0.625rem/1 var(--display);
		letter-spacing: 0.14em;
		text-transform: uppercase;
	}
	.num {
		font: 600 1.75rem/1 var(--display);
		font-variant-numeric: tabular-nums;
	}
	.days button.active .num {
		color: var(--brass);
	}
	.day-heading {
		margin: 3rem 0 1rem;
		font: italic 400 1.375rem/1.3 var(--body);
		letter-spacing: 0;
		color: var(--muted);
	}
	.note {
		margin-top: 1.5rem;
		font-size: 0.9375rem;
		color: var(--muted);
	}

	/* Films */
	.showing {
		padding-top: 0;
	}
	.count {
		font: 500 0.75rem/1 var(--display);
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: var(--muted);
	}
	.films {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(min(100%, 14rem), 1fr));
		gap: 3rem 1.75rem;
		margin-top: 3rem;
		padding-top: 2rem;
		border-top: 1px solid var(--line);
	}
	.soon {
		padding-top: 0;
	}

	/* Regulars */
	.regulars-wrap {
		background: var(--smoke);
	}
	.regulars {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 3rem clamp(2rem, 5vw, 5rem);
		margin-top: 3.5rem;
	}
	.regular.offset {
		margin-top: 6rem;
	}
	.frame {
		overflow: hidden;
	}
	.frame :global(img) {
		width: 100%;
		aspect-ratio: 4 / 3;
		object-fit: cover;
		transition: transform 1.2s cubic-bezier(0.2, 0.7, 0.2, 1);
	}
	.regular:hover .frame :global(img) {
		transform: scale(1.04);
	}
	.when {
		margin-top: 1.5rem;
		font: 600 0.6875rem/1.3 var(--display);
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: var(--brass);
	}
	.regulars h3,
	.plain h3 {
		margin-top: 0.75rem;
		font-size: clamp(1.4rem, 2.2vw, 1.75rem);
	}
	.text {
		margin-top: 0.75rem;
		max-width: 32rem;
		color: var(--muted);
	}
	.plain {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 2rem clamp(2rem, 5vw, 5rem);
		margin-top: 5rem;
	}
	.plain li {
		padding-top: 0.25rem;
		border-top: 1px solid var(--line);
	}

	/* Membership */
	.member {
		position: relative;
		overflow: hidden;
		background: var(--velvet);
		padding-block: clamp(4.5rem, 9vw, 7.5rem);
	}
	.rings {
		position: absolute;
		right: -14rem;
		top: 50%;
		width: 60rem;
		transform: translateY(-50%);
		fill: none;
		stroke: rgb(243 238 228 / 0.12);
	}
	.member .eyebrow,
	.member h2 em {
		color: var(--screen);
	}
	.member-inner {
		position: relative;
		display: grid;
		grid-template-columns: 1.2fr 1fr;
		gap: 3rem 5rem;
		align-items: center;
	}
	.member .lead {
		margin: 1.5rem 0 2rem;
		color: var(--screen);
	}
	.member .button {
		background: var(--screen);
		border-color: var(--screen);
	}
	.member .button:hover {
		background: transparent;
		color: var(--screen);
	}
	.card {
		display: grid;
		align-content: space-between;
		justify-self: center;
		width: min(100%, 24rem);
		aspect-ratio: 1.586;
		padding: 1.5rem;
		border-radius: 14px;
		background:
			radial-gradient(circle at 85% 10%, rgb(255 255 255 / 0.18), transparent 50%),
			linear-gradient(135deg, #1d1a1f, #0b0a0c);
		box-shadow:
			0 30px 60px -20px rgb(0 0 0 / 0.6),
			inset 0 0 0 1px rgb(201 164 92 / 0.35);
		transform: rotate(-6deg);
		transition: transform 0.6s cubic-bezier(0.2, 0.7, 0.2, 1);
	}
	.card:hover {
		transform: rotate(-2deg) translateY(-6px);
	}
	.card-top {
		display: flex;
		align-items: center;
		gap: 0.6rem;
		font: 700 0.8125rem/1 var(--display);
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}
	.card-level {
		font: italic 400 2.5rem/1 var(--body);
		color: var(--brass);
	}
	.card-foot {
		display: flex;
		justify-content: space-between;
		font: 500 0.625rem/1 var(--display);
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: var(--muted);
	}

	/* Visit */
	.visit {
		position: relative;
		display: grid;
		min-height: min(92svh, 52rem);
		align-items: end;
		isolation: isolate;
	}
	.visit :global(.visit-photo) {
		position: absolute;
		inset: 0;
		z-index: -1;
		width: 100%;
		height: 100%;
		object-fit: cover;
	}
	.visit-inner {
		padding-block: clamp(3rem, 8vw, 6rem);
	}
	.visit-card {
		max-width: 34rem;
		padding: clamp(1.75rem, 4vw, 3rem);
		background: rgb(16 14 18 / 0.86);
		backdrop-filter: blur(10px);
	}
	.visit .lead {
		margin-top: 1rem;
	}
	.hours {
		margin: 1.75rem 0 2rem;
		border-top: 1px solid var(--line);
	}
	.hours div {
		display: flex;
		justify-content: space-between;
		gap: 1rem;
		padding-block: 0.6rem;
		border-bottom: 1px solid var(--line);
		font-size: 0.9375rem;
	}
	.hours dd {
		margin: 0;
		color: var(--muted);
		text-align: right;
	}

	@media (max-width: 52rem) {
		.regulars,
		.plain,
		.member-inner {
			grid-template-columns: 1fr;
		}
		.regular.offset {
			margin-top: 0;
		}
		.tonight {
			grid-template-columns: 1fr;
			gap: 0.75rem;
		}
		.tonight li:first-child {
			border-left: 0;
		}
		.tonight li:first-child a {
			padding-left: 0;
		}
	}
	@media (max-width: 40rem) {
		.films {
			grid-template-columns: 1fr 1fr;
			gap: 2rem 1rem;
		}
		.hero h1 span {
			display: block;
		}
		.hero h1 {
			font-size: clamp(2.6rem, 14vw, 4rem);
		}
		.orbit {
			inset: -12% -10%;
		}
		.hero .eyebrow::before {
			display: none;
		}
	}
	@media (prefers-reduced-motion: reduce) {
		.planet {
			offset-distance: 92%;
		}
	}
</style>
