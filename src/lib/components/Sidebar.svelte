<script lang="ts">
	import { onMount, onDestroy, type Snippet } from 'svelte';

	let { children, title = 'Options' }: { children?: Snippet; title?: string } = $props(); // 'children' is the Svelte 5 way to handle slots
    
	let isOpen = $state(false); // Reactive state rune

	const toggleMenu = () => {
		isOpen = !isOpen;
	};

	// Delegate clicks from slot content to close the menu when an anchor is activated.
	let wrapperEl: HTMLElement | null = null;
	let _clickHandler: (e: Event) => void;

	onMount(() => {
		_clickHandler = (e: Event) => {
			const target = e.target as Element | null;
			const anchor = target?.closest('a');
			if (anchor) toggleMenu();
		};
		if (wrapperEl) wrapperEl.addEventListener('click', _clickHandler);
	});

	onDestroy(() => {
		if (wrapperEl && _clickHandler) wrapperEl.removeEventListener('click', _clickHandler);
	});
</script>

<!-- The Toggle Button -->
<div class="has-text-centered">
    <button 
        class="button is-primary is-medium is-dark menu-trigger" 
        onclick={toggleMenu} title="Show courses menu"
        aria-label="Show courses menu">
        <i class="fa fa-book" aria-hidden="true"></i>
        <div class="is-hidden-desktop pl-2">
            <span>Select Course</span>
        </div>
    </button>
</div>

<!-- The Side Navigation -->

<aside class="menu side-nav {isOpen ? 'is-active' : ''} has-background-black-bis" aria-label={title}>
	<div class="side-nav-header">
		<span class="side-nav-title has-text-weight-semibold has-text-primary">
			{title}
		</span>
		<button
			type="button"
			onclick={toggleMenu}
			class="button has-text-danger has-background-dark is-rounded side-nav-close"
			title="Close menu"
			aria-label="Close Menu"
		>
			<span class="icon">
				<i class="fa fa-times" aria-hidden="true"></i>
			</span>
		</button>
	</div>
	<div class="menu-content-wrapper" bind:this={wrapperEl}>
		{@render children?.()}
	</div>
</aside>

<!-- Overlay -->
{#if isOpen}
	<div 
		class="nav-overlay" 
		onclick={toggleMenu} 
		onkeydown={(e) => e.key === 'Escape' && toggleMenu()} 
		role="button" 
		tabindex="0"
	></div>
{/if}

<style>
	.menu-trigger {
		z-index: 20; /* Below the navbar (30) but above content */
	}

	.side-nav {
		position: fixed;
		top: 0;
		left: -280px; /* Slightly wider for better breathing room */
		width: 280px;
		height: 100vh;
		background-color: white;
		z-index: 2500;
		padding: 1rem 1.25rem 2rem;
		box-shadow: 5px 0 15px rgba(0, 0, 0, 0.05);
		transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
		overflow-y: auto;
        border-right: 1px solid #0fb398;
	}

	.side-nav-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
		padding-bottom: 0.75rem;
		margin-bottom: 0.75rem;
		border-bottom: 1px solid rgba(255, 255, 255, 0.08);
	}

	.side-nav-title {
		display: inline-flex;
		align-items: center;
		font-family: var(--app-display);
		font-size: 1.1rem;
		letter-spacing: 0.01em;
	}

	.side-nav-close {
		width: 2.25rem;
		height: 2.25rem;
		padding: 0;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		border: 1px solid rgba(255, 255, 255, 0.12);
		transition: border-color 0.2s ease, transform 0.2s ease;
	}

	.side-nav-close:hover {
		border-color: currentColor;
		transform: scale(1.05);
	}

	/* Use transform for better performance than 'left' */
	.side-nav.is-active {
		transform: translateX(280px);
	}

	.nav-overlay {
		position: fixed;
		top: 0;
		left: 0;
		width: 100vw;
		height: 100vh;
		background: rgba(0, 0, 0, 0.4);
		backdrop-filter: blur(2px); /* Modern touch */
		z-index: 999;
	}

	/* Bulma adjustment: Ensure links look good in a narrow sidebar */
	:global(.menu-list a) {
		border-radius: 6px;
	}
</style>
