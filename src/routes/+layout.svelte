<script>
	import favicon from '$lib/assets/favicon.png';
	import logo from '$lib/assets/logo.png'; // adjust path as needed
	import Icon from '@iconify/svelte';
	import '@fontsource-variable/geist';

	let { children } = $props();

	let mobileMenuOpen = $state(false);

	function toggleMobileMenu() {
		mobileMenuOpen = !mobileMenuOpen;
	}

	// Add email subscription functionality
	let email = $state('');

	function handleEmailSubmit() {
		if (email) {
			console.log('Email submitted:', email);
			// Add your email submission logic here
			email = '';
		}
	}
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<!-- Navbar -->
<nav class="navbar">
	<div class="navbar-container">
		<div class="mobile-left-controls">
			<!-- Mobile hamburger menu -->
			<button class="hamburger-menu" class:active={mobileMenuOpen} onclick={toggleMobileMenu}>
				<Icon icon="mdi:menu" width="24" height="24" />
			</button>

			<!-- Mobile search icon -->
			<button class="nav-icon mobile-search">
				<Icon icon="mingcute:search-line" width="24" height="24" />
			</button>
		</div>

		<!-- Left menu links (desktop) / Mobile menu overlay -->
		<div class="navbar-left" class:mobile-menu-open={mobileMenuOpen}>
			<a href="/shop" class="nav-link" onclick={() => (mobileMenuOpen = false)}>
				<span>Shop</span>
				<span class="nav-arrow mobile-only">
					<Icon icon="mdi:arrow-right" width="16" height="16" />
				</span>
			</a>
			<a href="/explore" class="nav-link" onclick={() => (mobileMenuOpen = false)}>
				<span>Explore</span>
				<span class="nav-arrow mobile-only">
					<Icon icon="mdi:arrow-right" width="16" height="16" />
				</span>
			</a>
			<a href="/support" class="nav-link" onclick={() => (mobileMenuOpen = false)}>
				<span>Support</span>
				<span class="nav-arrow mobile-only">
					<Icon icon="mdi:arrow-right" width="16" height="16" />
				</span>
			</a>

			<!-- Mobile-only additional menu links -->
			<div class="mobile-only-section">
				<a href="/about" class="nav-link mobile-only" onclick={() => (mobileMenuOpen = false)}
					>About</a
				>
				<a href="/journal" class="nav-link mobile-only" onclick={() => (mobileMenuOpen = false)}
					>Journal</a
				>
				<a href="/contact" class="nav-link mobile-only" onclick={() => (mobileMenuOpen = false)}
					>Contact</a
				>

				<!-- Social links -->
				<div class="mobile-social-links">
					<a href="#" class="social-link">
						<Icon icon="mdi:instagram" width="24" height="24" />
					</a>
					<a href="#" class="social-link">
						<Icon icon="mdi:facebook" width="24" height="24" />
					</a>
					<a href="#" class="social-link">
						<Icon icon="mdi:twitter" width="24" height="24" />
					</a>
					<a href="#" class="social-link">
						<Icon icon="mdi:youtube" width="24" height="24" />
					</a>
				</div>

				<!-- Horizontal line -->
				<hr class="mobile-divider" />

				<!-- Currency dropdown for mobile -->
				<div class="mobile-currency-section">
					<select class="mobile-currency-select">
						<option>USD - US Dollar</option>
						<option>EUR - Euro</option>
						<option>GBP - British Pound</option>
						<option>CAD - Canadian Dollar</option>
						<option>AUD - Australian Dollar</option>
					</select>
				</div>
			</div>
		</div>

		<!-- Center logo -->
		<div class="navbar-center">
			<img src={logo} alt="Logo" class="logo" />
		</div>

		<!-- Right icons -->
		<div class="navbar-right">
			<!-- Currency converter (desktop only) -->
			<select class="currency-select desktop-only">
				<option>USD</option>
				<option>EUR</option>
				<option>GBP</option>
			</select>

			<!-- Search icon (desktop only) -->
			<button class="nav-icon desktop-only">
				<Icon icon="mingcute:search-line" width="24" height="24" />
			</button>

			<!-- Profile icon (desktop only) -->
			<button class="nav-icon desktop-only">
				<Icon icon="line-md:account" width="24" height="24" />
			</button>

			<!-- Basket icon (always visible) -->
			<button class="nav-icon basket-icon">
				<Icon icon="uil:shopping-basket" width="24" height="24" />
			</button>
		</div>
	</div>
</nav>

{@render children?.()}

<!-- Footer -->
<footer class="footer">
	<div class="footer-container">
		<!-- Newsletter Section -->
		<div class="newsletter-section">
			<h2 class="newsletter-title">JOIN NOMORA</h2>
			<p class="newsletter-description">
				Escape the Ordinary. Travel philosophy, packing guides, and inspiration for the road less
				traveled.
			</p>
			<div class="email-input-wrapper">
				<div class="input-with-button">
					<input
						type="email"
						placeholder="Enter your email"
						bind:value={email}
						class="email-input"
					/>
					<button class="email-submit" onclick={handleEmailSubmit}>
						<Icon icon="mdi:arrow-right" width="20" height="20" />
					</button>
				</div>
			</div>
		</div>

		<!-- Footer Columns -->
		<div class="footer-columns">
			<!-- Column 1 -->
			<div class="footer-column">
				<h4 class="column-title">Concierge</h4>
				<ul class="column-links">
					<li><a href="/shop/faq">FAQ</a></li>
					<li><a href="/shop/customer-support">Customer Support</a></li>
					<li><a href="/shop/start-a-return">Start a Return</a></li>
					<li><a href="/shop/privacy-policy">Privacy Policy</a></li>
					<li><a href="/shop/contact">Contact</a></li>
				</ul>
			</div>

			<!-- Column 2 -->
			<div class="footer-column">
				<h4 class="column-title">Explore</h4>
				<ul class="column-links">
					<li><a href="/explore/about">About</a></li>
					<li><a href="/explore/story">Story</a></li>
					<li><a href="/explore/journal">Journal</a></li>
				</ul>
			</div>

			<!-- Column 3 -->
			<div class="footer-column">
				<h4 class="column-title">Social</h4>
				<ul class="column-links">
					<li><a href="/about">Instagram</a></li>
					<li><a href="/sustainability">Facebook</a></li>
					<li><a href="/careers">TikTok</a></li>
					<li><a href="/press">YouTube</a></li>
				</ul>
			</div>

			<!-- Currency Converter -->
			<div class="footer-column">
				<select class="footer-currency-select">
					<option value="USD">USD - US Dollar</option>
					<option value="EUR">EUR - Euro</option>
					<option value="GBP">GBP - British Pound</option>
					<option value="CAD">CAD - Canadian Dollar</option>
					<option value="AUD">AUD - Australian Dollar</option>
				</select>
			</div>
		</div>
	</div>

	<!-- Copyright Section -->
	<div class="copyright-section">
		<div class="copyright-container">
			<p class="copyright-text">© {new Date().getFullYear()} Nomora. All rights reserved.</p>
		</div>
	</div>
</footer>

<style lang="scss">
	:global(html, body) {
		margin: 0;
		padding: 0;
		width: 100%;
		height: 100%;
	}

	:global(*) {
		box-sizing: border-box;
	}
	
	:global(body) {
		font-family: 'Geist Variable', sans-serif;
	}

	.navbar {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		z-index: 50;
		border-bottom: 1px solid rgba(0, 0, 0, 0.1);
		transition: background-color 0.3s ease;

		&:hover {
			background-color: rgba(255, 255, 255, 0.4);
		}

		.mobile-left-controls {
			display: none;

			.hamburger-menu,
			.mobile-search {
				background: none;
				border: none;
			}

			@media (max-width: 768px) {
				display: flex;
				align-items: center;
				gap: 0.2rem;
			}
		}

		.navbar-container {
			position: relative;
			max-width: 1200px;
			margin: 0 auto;
			padding: 0 1rem;
			display: flex;
			align-items: center;
			justify-content: space-between;
			height: 64px;

			@media (min-width: 768px) {
				padding: 0 1.5rem;
			}

			@media (min-width: 1024px) {
				padding: 0 2rem;
			}
		}

		.navbar-left {
			display: flex;
			gap: 2rem;

			@media (max-width: 768px) {
				position: fixed;
				top: 64px;
				left: 0;
				right: 0;
				background: white;
				border-top: 1px solid rgba(0, 0, 0, 0.1);
				flex-direction: column;
				padding: 1rem;
				transform: translateX(-100%);
				transition: transform 0.3s ease;
				z-index: 40;
				display: flex;
				gap: 0;

				&.mobile-menu-open {
					transform: translateX(0);
				}

				.nav-link {
					padding: 1rem 0;
					border-bottom: 1px solid #f3f4f6;
					display: flex;
					justify-content: space-between;
					align-items: center;

					&:last-child {
						border-bottom: none;
					}

					.nav-arrow {
						width: 24px;
						height: 24px;
						background-color: #f3f4f6;
						border-radius: 50%;
						display: flex;
						align-items: center;
						justify-content: center;
						color: #6b7280;
						transition: all 0.2s ease;

						@media (min-width: 768px) {
							display: none;
						}
					}

					&:hover .nav-arrow {
						background-color: #e5e7eb;
						color: #374151;
					}
				}
			}

			.mobile-only {
				@media (min-width: 768px) {
					display: none;
				}
			}

			.nav-link {
				color: #d3d3d3;
				font-weight: 500;
				text-decoration: none;
				transition: color 0.2s ease;

				@media (max-width: 768px) {
					color: #374151;
				}

				&:hover {
					color: #111827;
				}
			}

			.mobile-only-section {
				display: flex;
				flex-direction: column;

				@media (min-width: 768px) {
					display: none;
				}
			}

			.nav-link.mobile-only {
				@media (min-width: 768px) {
					display: none;
				}
			}

			.mobile-social-links {
				display: flex;
				gap: 1rem;
				padding: 1rem 0;

				.social-link {
					color: #6b7280;
					transition: color 0.2s ease;

					&:hover {
						color: #111827;
					}
				}
			}

			.mobile-divider {
				border: none;
				border-top: 1px solid #e5e7eb;
				margin: 0.2rem 0;
			}

			.mobile-currency-section {
				padding-top: 0.5rem;

				.mobile-currency-select {
					width: 40%;
					padding: 0.75rem;
					border: 1px solid #d1d5db;
					border-radius: 0.375rem;
					background: white;
					font-size: 0.875rem;
					color: #374151;
					cursor: pointer;

					&:focus {
						outline: none;
						border-color: #374151;
					}
				}
			}
		}

		.navbar-center {
			position: absolute;
			left: 50%;
			transform: translateX(-50%);
			top: 50%;
			transform: translate(-50%, -50%);

			.logo {
				height: 32px;
				width: auto;

				@media (max-width: 768px) {
					height: 24px;
				}
			}
		}

		.navbar-right {
			display: flex;
			align-items: center;
			gap: 1rem;

			.desktop-only {
				@media (max-width: 768px) {
					display: none;
				}
			}

			.currency-select {
				background: transparent;
				border: none;
				font-size: 0.875rem;
				font-weight: 500;
				color: #d3d3d3;
				cursor: pointer;

				@media (max-width: 768px) {
					color: #374151;
				}

				&:focus {
					outline: none;
				}
			}

			.nav-icon {
				padding: 0.5rem;
				color: #d3d3d3;
				background: none;
				border: none;
				cursor: pointer;
				transition: color 0.2s ease;

				@media (max-width: 768px) {
					color: #374151;
				}

				&:hover {
					color: #111827;
				}
			}
		}
	}

	.footer {
		border-top: 1px solid #e5e7eb;
		background: #f9fafb;
		padding: 3rem 0 0 0;

		.footer-container {
			max-width: 1200px;
			margin: 0 auto;
			padding: 0 2rem;

			@media (min-width: 768px) {
				display: grid;
				grid-template-columns: 1fr 2fr;
				gap: 4rem;
			}

			.newsletter-section {
				margin-bottom: 3rem;

				@media (min-width: 768px) {
					margin-bottom: 0;
				}

				.newsletter-title {
					font-size: 1.5rem;
					font-weight: 400;
					color: #111827;
					margin-bottom: 1rem;

					@media (max-width: 768px) {
						font-size: 1rem;
					}
				}

				.newsletter-description {
					color: #6b7280;
					line-height: 1.6;
					margin-bottom: 2rem;
					max-width: 400px;
				}

				.email-input-wrapper {
					max-width: 400px;

					.input-with-button {
						display: flex;
						align-items: center;
						border-bottom: 2px solid #d1d5db;
						padding-bottom: 0.5rem;
						transition: border-color 0.2s ease;

						&:focus-within {
							border-bottom-color: #374151;
						}

						.email-input {
							flex: 1;
							background: transparent;
							border: none;
							padding: 0.5rem 0;
							font-size: 0.875rem;

							&:focus {
								outline: none;
							}

							&::placeholder {
								color: #9ca3af;
							}
						}

						.email-submit {
							width: 30px;
							height: 30px;
							background: #d3d3d3;
							color: white;
							border: none;
							border-radius: 50%;
							cursor: pointer;
							transition: background-color 0.2s ease;
							display: flex;
							align-items: center;
							justify-content: center;
							flex-shrink: 0;
							margin-left: 1rem;

							&:hover {
								background: #1f2937;
							}
						}
					}
				}
			}

			.footer-columns {
				display: grid;
				grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
				gap: 2rem;

				@media (max-width: 768px) {
					grid-template-columns: repeat(2, 1fr);
				}

				.footer-column {
					.column-title {
						font-size: 1rem;
						font-weight: 600;
						color: #111827;
						margin-bottom: 1rem;
					}

					.column-links {
						list-style: none;
						padding: 0;
						margin: 0;

						li {
							margin-bottom: 0.75rem;

							a {
								color: #6b7280;
								text-decoration: none;
								font-size: 0.875rem;
								transition: color 0.2s ease;

								&:hover {
									color: #111827;
								}
							}
						}
					}

					.footer-currency-select {
						width: 100%;
						padding: 0.5rem;
						border: 1px solid #d1d5db;
						border-radius: 0.375rem;
						background: white;
						font-size: 0.875rem;
						color: #374151;
						cursor: pointer;
						margin-top: 1rem;

						&:focus {
							outline: none;
							border-color: #374151;
						}
					}
				}
			}
		}

		.copyright-section {
			// border-top: 1px solid #e5e7eb;
			// background: #f3f4f6;
			padding: 1.5rem 0;
			margin-top: 2rem;

			.copyright-container {
				max-width: 1200px;
				margin: 0 auto;
				padding: 0 2rem;

				.copyright-text {
					color: #6b7280;
					font-size: 0.875rem;
					margin: 0;
				}
			}
		}
	}
</style>
