<script lang="ts">
	import { site } from '#lib/data/site.ts';
</script>

<footer class="footer">
	<div class="container grid">
		<div>
			<p class="tagline">{site.tagline}</p>
		</div>
		<div>
			<h2 class="label">Find us</h2>
			<p>{site.address.building}<br />{site.address.street}, {site.address.town}</p>
		</div>
		<div>
			<h2 class="label">Box office</h2>
			<p>
				<a href="tel:{site.phone.replaceAll(' ', '')}">{site.phone}</a><br />
				<a href="mailto:{site.email}">{site.email}</a>
			</p>
		</div>
		<div>
			<h2 class="label">More</h2>
			<p><a href="/about/">About the cinema</a><br /><a href="/visit/">Prices &amp; access</a><br /><a href="/membership/">Membership</a></p>
		</div>
	</div>
	<div class="container wordmark" aria-hidden="true">
		<svg class="ring" viewBox="0 0 1000 200" preserveAspectRatio="none">
			<ellipse cx="500" cy="100" rx="496" ry="96" />
		</svg>
		<span>{site.name}</span>
	</div>
	<div class="container bottom">
		<p>{site.name} is a fictional cinema — a demo site; its content, images and videos were generated with AI.</p>
		<p>© {new Date().getFullYear()} Orrery Trust</p>
	</div>
</footer>

<style>
	.footer {
		overflow: hidden;
		border-top: 1px solid var(--line);
		background: #0a090b;
		font-size: 0.9375rem;
	}
	.grid {
		display: grid;
		grid-template-columns: 1.6fr 1fr 1fr 1fr;
		gap: 2rem;
		padding-block: 4.5rem 3rem;
	}
	.tagline {
		max-width: 22rem;
		font: italic 400 1.375rem/1.4 var(--body);
	}
	.label {
		margin-bottom: 0.9rem;
		font: 600 0.625rem/1 var(--display);
		letter-spacing: 0.16em;
		text-transform: uppercase;
		color: var(--brass);
	}
	.grid p {
		line-height: 1.8;
	}
	.grid a {
		color: var(--screen);
		text-decoration: none;
	}
	.grid a:hover {
		color: var(--brass);
	}
	.wordmark {
		position: relative;
		display: grid;
		place-items: center;
		padding-block: 2.5rem;
	}
	.wordmark span {
		font: 800 clamp(2rem, 9.2vw, 8.4rem) / 1.08 var(--display);
		letter-spacing: 0.02em;
		text-transform: uppercase;
		color: var(--screen);
		white-space: nowrap;
	}
	.ring {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		fill: none;
		stroke: rgb(201 164 92 / 0.55);
		stroke-width: 1;
		vector-effect: non-scaling-stroke;
		transform: rotate(-3deg);
	}
	.bottom {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		gap: 0.5rem 2rem;
		padding-block: 1.5rem 2.25rem;
		border-top: 1px solid var(--line);
		color: var(--muted);
		font-size: 0.875rem;
	}
	@media (max-width: 52rem) {
		.grid {
			grid-template-columns: 1fr 1fr;
		}
		.grid > :first-child {
			grid-column: 1 / -1;
		}
	}
</style>
