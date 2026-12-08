<script lang="ts">
	import { page } from '$app/state';
	import { site } from '#lib/data/site.ts';
	import Logo from './Logo.svelte';

	const links = [
		{ href: '/#whats-on', label: 'What’s on' },
		{ href: '/visit/', label: 'Visit' },
		{ href: '/membership/', label: 'Membership' },
		{ href: '/about/', label: 'About' }
	];

	function current(href: string): boolean {
		return !href.includes('#') && page.url.pathname === href;
	}
</script>

<header class="header">
	<div class="container row">
		<a class="brand" href="/">
			<Logo />
			<span>{site.name}</span>
		</a>
		<nav aria-label="Main">
			<ul class="links">
				{#each links as link (link.href)}
					<li>
						<a href={link.href} aria-current={current(link.href) ? 'page' : undefined}>{link.label}</a>
					</li>
				{/each}
			</ul>
		</nav>
		<a class="phone" href="tel:{site.phone.replaceAll(' ', '')}">
			<span>Box office</span>
			{site.phone}
		</a>
		<details class="menu">
			<summary>Menu</summary>
			<ul>
				{#each links as link (link.href)}
					<li><a href={link.href}>{link.label}</a></li>
				{/each}
				<li><a href="tel:{site.phone.replaceAll(' ', '')}">Box office {site.phone}</a></li>
			</ul>
		</details>
	</div>
</header>

<style>
	.header {
		position: sticky;
		top: 0;
		z-index: 20;
		background: rgb(16 14 18 / 0.72);
		backdrop-filter: blur(14px) saturate(1.2);
		border-bottom: 1px solid var(--line);
	}
	.row {
		display: flex;
		align-items: center;
		gap: 2.5rem;
		min-height: 4.25rem;
	}
	.brand {
		display: inline-flex;
		align-items: center;
		gap: 0.7rem;
		color: var(--screen);
		text-decoration: none;
		font: 700 0.9375rem/1 var(--display);
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}
	.brand :global(.logo) {
		transition: transform 0.6s cubic-bezier(0.2, 0.8, 0.2, 1);
	}
	.brand:hover :global(.logo) {
		transform: rotate(-35deg);
	}
	nav {
		margin-left: auto;
	}
	.links {
		display: flex;
		gap: 2rem;
	}
	.links a {
		position: relative;
		color: var(--screen);
		text-decoration: none;
		font: 500 0.6875rem/1 var(--display);
		letter-spacing: 0.16em;
		text-transform: uppercase;
	}
	.links a::after {
		content: '';
		position: absolute;
		left: 50%;
		bottom: -0.7rem;
		width: 5px;
		height: 5px;
		border-radius: 50%;
		background: var(--brass);
		transform: translateX(-50%) scale(0);
		transition: transform 0.25s;
	}
	.links a:hover::after,
	.links a[aria-current='page']::after {
		transform: translateX(-50%) scale(1);
	}
	.phone {
		display: grid;
		gap: 0.3rem;
		padding-left: 2rem;
		border-left: 1px solid var(--line);
		text-align: left;
		color: var(--screen);
		text-decoration: none;
		font: 500 0.8125rem/1 var(--display);
		font-variant-numeric: tabular-nums;
	}
	.phone span {
		font: 600 0.5625rem/1 var(--display);
		letter-spacing: 0.18em;
		text-transform: uppercase;
		color: var(--brass);
	}
	.phone:hover {
		color: var(--brass);
	}
	.menu {
		display: none;
		position: relative;
		margin-left: auto;
	}
	.menu summary {
		cursor: pointer;
		list-style: none;
		padding: 0.6rem 1rem;
		border: 1px solid rgb(243 238 228 / 0.4);
		border-radius: 999px;
		font: 600 0.6875rem/1 var(--display);
		letter-spacing: 0.14em;
		text-transform: uppercase;
	}
	.menu summary::-webkit-details-marker {
		display: none;
	}
	.menu ul {
		position: absolute;
		right: 0;
		top: calc(100% + 0.75rem);
		min-width: 16rem;
		padding: 0.5rem 1.25rem;
		background: var(--smoke);
		border: 1px solid var(--line);
	}
	.menu li + li {
		border-top: 1px solid var(--line);
	}
	.menu a {
		display: block;
		padding: 0.9rem 0;
		color: var(--screen);
		text-decoration: none;
		font: 600 0.9375rem/1.2 var(--display);
	}
	@media (max-width: 52rem) {
		nav,
		.phone {
			display: none;
		}
		.menu {
			display: block;
		}
	}
</style>
