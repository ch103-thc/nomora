<script>
	import { onMount } from 'svelte';
	import Icon from '@iconify/svelte';

	// Add these new variables for the carousel
	let currentSlide = $state(0);
	let carouselContainer;

	// Sample product data - replace with your actual products
	const products = [
		{
			id: 1,
			title: 'LocationX™ Tee Boxy',
			price: '$45',
			colors: [
				{
					color: '#FFFFFF',
					image: '/img/locationx-tee-boxy-white.jpg',
					hoverImage: '/img/locationx-tee-boxy-white-hover.jpg'
				},
				{
					color: '#000000',
					image: '/img/locationx-tee-boxy-black.jpg',
					hoverImage: '/img/locationx-tee-boxy-black-hover.jpg'
				},
				{
					color: '#95A370',
					image: '/img/locationx-tee-boxy-lichen.jpg',
					hoverImage: '/img/locationx-tee-boxy-lichen-hover.jpg'
				},
				{
					color: '#B7B09C',
					image: '/img/locationx-tee-boxy-stone.jpg',
					hoverImage: '/img/locationx-tee-boxy-stone-hover.jpg'
				}
			],
			selectedColorIndex: 0 // Default to first color
		},
		{
			id: 2,
			title: 'Evolution Shorts',
			price: '$68',
			colors: [
				{
					color: '#635147',
					image: '/img/evolution-shorts-umber.png',
					hoverImage: '/img/evolution-shorts-umber-hover.jpg'
				},
				{
					color: '#000068',
					image: '/img/evolution-shorts-navy.jpg',
					hoverImage: '/img/evolution-shorts-navy-hover.jpg'
				},
				{
					color: '#CDC4AA',
					image: '/img/evolution-shorts-sand.jpg',
					hoverImage: '/img/evolution-shorts-sand-hover.jpg'
				}
			],
			selectedColorIndex: 0
		},
		{
			id: 3,
			title: 'Ventra™ Tee',
			price: '$89',
			colors: [
				{
					color: '#000000',
					image: '/img/ventra-tee-black.jpg',
					hoverImage: '/img/ventra-tee-black-hover.jpg'
				},
				{
					color: '#E0DCC8',
					image: '/img/ventra-tee-oat.jpg',
					hoverImage: '/img/ventra-tee-oat-hover.jpg'
				},
				{
					color: '#525B41',
					image: '/img/ventra-tee-cypress.jpg',
					hoverImage: '/img/ventra-tee-cypress-hover.jpg'
				},
				{
					color: '#635147',
					image: '/img/ventra-tee-umber.jpg',
					hoverImage: '/img/ventra-tee-umber-hover.jpg'
				}
			],
			selectedColorIndex: 0
		},
		{
			id: 4,
			title: 'Ventra™ Camp Shirt',
			price: '$95',
			colors: [
				{
					color: '#635147',
					image: '/img/ventra-camp-shirt-umber.jpg',
					hoverImage: '/img/ventra-camp-shirt-umber-hover.jpg'
				},
				{
					color: '#E0DCC8',
					image: '/img/ventra-camp-shirt-oat.png',
					hoverImage: '/img/ventra-camp-shirt-oat-hover.jpg'
				},
				{
					color: '#525B41',
					image: '/img/ventra-camp-shirt-cypress.jpg',
					hoverImage: '/img/ventra-camp-shirt-cypress-hover.jpg'
				},
				{
					color: '#000000',
					image: '/img/ventra-camp-shirt-black.jpg',
					hoverImage: '/img/ventra-camp-shirt-black-hover.jpg'
				}
			],
			selectedColorIndex: 0
		},
		{
			id: 5,
			title: 'Ventra™ Shorts',
			price: '$125',
			colors: [
				{
					color: '#000000',
					image: '/img/ventra-shorts-black.png',
					hoverImage: '/img/ventra-shorts-black-hover.jpg'
				},
				{
					color: '#635147',
					image: '/img/ventra-shorts-umber.jpg',
					hoverImage: '/img/ventra-shorts-umber-hover.jpg'
				}
			],
			selectedColorIndex: 0
		},
		{
			id: 6,
			title: 'Limitless Shirt',
			price: '$38',
			colors: [
				{
					color: '#808080',
					image: '/img/limitless-shirt-concrete.jpg',
					hoverImage: '/img/limitless-shirt-concrete-hover.jpg'
				},
				{
					color: '#660033',
					image: '/img/limitless-shirt-burgundy.jpg',
					hoverImage: '/img/limitless-shirt-burgundy-hover.jpg'
				},
				{
					color: '#A5B9C6',
					image: '/img/limitless-shirt-lightblue.jpg',
					hoverImage: '/img/limitless-shirt-lightblue-hover.jpg'
				},
				{
					color: '#E2E8F0',
					image: '/img/limitless-shirt-smoke.jpg',
					hoverImage: '/img/limitless-shirt-smoke-hover.jpg'
				}
			],
			selectedColorIndex: 0
		},
		{
			id: 7,
			title: 'LocationX™ Tee Regular',
			price: '$78',
			colors: [
				{
					color: '#000000',
					image: '/img/locationx-tee-regular-black.jpg',
					hoverImage: '/img/locationx-tee-regular-black-hover.jpg'
				},
				{
					color: '#95A370',
					image: '/img/locationx-tee-regular-lichen.jpg',
					hoverImage: '/img/locationx-tee-regular-lichen-hover.jpg'
				},
				{
					color: '#B7B09C',
					image: '/img/locationx-tee-regular-stone.jpg',
					hoverImage: '/img/locationx-tee-regular-stone-hover.jpg'
				},
				{
					color: '#FFFFFF',
					image: '/img/locationx-tee-regular-white.jpg',
					hoverImage: '/img/locationx-tee-regular-white-hover.jpg'
				}
			],
			selectedColorIndex: 0
		},
		{
			id: 8,
			title: 'Limitless Short Sleeve Shirt',
			price: '$78',
			colors: [
				{
					color: '#E2E8F0',
					image: '/img/limitless-short-sleeve-shirt-smoke.jpg',
					hoverImage: '/img/limitless-short-sleeve-shirt-smoke-hover.jpg'
				},
				{
					color: '#A5B9C6',
					image: '/img/limitless-short-sleeve-shirt-lightblue.jpg',
					hoverImage: '/img/limitless-short-sleeve-shirt-lightblue-hover.jpg'
				},
				{
					color: '#660033',
					image: '/img/limitless-short-sleeve-shirt-burgundy.jpg',
					hoverImage: '/img/limitless-short-sleeve-shirt-burgundy-hover.jpg'
				},
				{
					color: '#808080',
					image: '/img/limitless-short-sleeve-shirt-concrete.jpg',
					hoverImage: '/img/limitless-short-sleeve-shirt-concrete-hover.jpg'
				}
			],
			selectedColorIndex: 0
		},
		{
			id: 9,
			title: 'BreezeLinen™ Camp Shirt',
			price: '$78',
			colors: [
				{
					color: '#000000',
					image: '/img/breezelinen-camp-shirt-black.jpg',
					hoverImage: '/img/breezelinen-camp-shirt-black-hover.jpg'
				},
				{
					color: '#B7B09C',
					image: '/img/breezelinen-camp-shirt-stone.jpg',
					hoverImage: '/img/breezelinen-camp-shirt-stone-hover.jpg'
				}
			],
			selectedColorIndex: 0
		}
	];

	// 2. ADD STATE MANAGEMENT
	// Add this variable with the other state variables at the top:
	let productStates = $state(products.map((product) => ({ selectedColorIndex: 0 })));
	let hoveredProducts = $state(products.map(() => ({ isHovered: false })));

	// 3. ADD COLOR SELECTION FUNCTION
	// Add this function after the prevSlide function:
	function selectColor(productIndex, colorIndex) {
		productStates[productIndex].selectedColorIndex = colorIndex;
		productStates = [...productStates]; // Trigger reactivity
	}

	function handleProductHover(productIndex, isHovered) {
		hoveredProducts[productIndex].isHovered = isHovered;
		hoveredProducts = [...hoveredProducts]; // Trigger reactivity
	}

	function nextSlide() {
		if (currentSlide < products.length - 5) {
			currentSlide++;
		}
	}

	function prevSlide() {
		if (currentSlide > 0) {
			currentSlide--;
		}
	}
</script>

<!-- Video background -->
<div class="video-hero">
	<video class="hero-video" autoplay muted loop>
		<source src="/video/main-video.mp4" type="video/mp4" />
	</video>

	<!-- Overlay content -->
	<div class="hero-overlay">
		<!-- Left content -->
		<div class="hero-left">
			<div class="hero-text">Gear for the Escape.</div>
			<div class="hero-text">The Journey is the Destination™</div>
			<h2 class="hero-version">Nomora 2.0</h2>
		</div>

		<!-- Right content -->
		<div class="hero-right">
			<a href="/shop" class="shop-now-link">Shop Now</a>
		</div>
	</div>
</div>

<!-- Product Carousel Section -->
<section class="product-carousel">
	<div class="carousel-header">
		<h2 class="carousel-title">FEATURED PRODUCTS</h2>
		<div class="carousel-controls">
			<button class="carousel-arrow prev" on:click={prevSlide} disabled={currentSlide === 0}>
				<Icon icon="lucide:chevron-left" />
			</button>
			<button
				class="carousel-arrow next"
				on:click={nextSlide}
				disabled={currentSlide >= products.length - 5}
			>
				<Icon icon="lucide:chevron-right" />
			</button>
		</div>
	</div>

	<div class="carousel-container" bind:this={carouselContainer}>
		<div class="carousel-track" style="transform: translateX(-{currentSlide * 20}%)">
			{#each products as product, productIndex}
				<div class="product-card">
					<div
						class="product-image"
						on:mouseenter={() => handleProductHover(productIndex, true)}
						on:mouseleave={() => handleProductHover(productIndex, false)}
					>
						<img
							src={hoveredProducts[productIndex].isHovered &&
							product.colors[productStates[productIndex].selectedColorIndex].hoverImage
								? product.colors[productStates[productIndex].selectedColorIndex].hoverImage
								: product.colors[productStates[productIndex].selectedColorIndex].image}
							alt={product.title}
						/>
					</div>
					<div class="product-info">
						<div class="product-title">{product.title}</div>
						<div class="product-price">{product.price}</div>
						<div class="color-variations">
							{#each product.colors as colorOption, colorIndex}
								<div
									class="color-dot {productStates[productIndex].selectedColorIndex === colorIndex
										? 'active'
										: ''}"
									style="background-color: {colorOption.color}"
									on:click={() => selectColor(productIndex, colorIndex)}
									role="button"
									tabindex="0"
									on:keydown={(e) => e.key === 'Enter' && selectColor(productIndex, colorIndex)}
								></div>
							{/each}
						</div>
					</div>
				</div>
			{/each}
		</div>
	</div>
	<div class="view-all">
		<a href="/products">View All</a>
	</div>
</section>

<!-- Hero Banner Section -->
<section class="hero-banner">
	<div class="banner-image">
		<img src="/img/the-escape-collection.jpg" alt="The Escape Collection" />
		<div class="banner-content">
			<h2 class="banner-title">THE ESCAPE COLLECTION</h2>
			<p class="banner-text">
				CRAFTED TO SURVIVE RED-EYE FLIGHTS, JUNGLE TRAINS, ROOFTOP BEERS, HANG-DRIED MORNINGS, AND
				QUESTIONABLE DECISIONS.
			</p>
			<a href="/shop" class="banner-cta">Shop Now</a>
		</div>
	</div>
</section>

<!-- Feature Cards Section -->
<section class="feature-cards">
	<div class="cards-container">
		<div class="feature-card">
			<div class="card-image-wrapper">
				<img src="/img/tops.jpg" alt="Tops" />
				<div class="card-overlay">
					<div class="card-text">
						<h3 class="card-title">TOPS</h3>
						<p class="card-description">FOR GETTING LOST ON PURPOSE</p>
						<a href="/shop/urban" class="card-cta">SHOP NOW</a>
					</div>
				</div>
			</div>
		</div>

		<div class="feature-card">
			<div class="card-image-wrapper">
				<img src="/img/bottoms.jpg" alt="Bottoms" />
				<div class="card-overlay">
					<div class="card-text">
						<h3 class="card-title">BOTTOMS</h3>
						<p class="card-description">MADE FOR FLIGHTS, NIGHTS, AND ESCAPE ROUTES</p>
						<a href="/shop/outdoor" class="card-cta">SHOP NOW</a>
					</div>
				</div>
			</div>
		</div>

		<div class="feature-card">
			<div class="card-image-wrapper">
				<img src="/img/accessories.jpg" alt="Accessories" />
				<div class="card-overlay">
					<div class="card-text">
						<h3 class="card-title">ACCESSORIES</h3>
						<p class="card-description">ESSENTIALS FOR THE LONG WAY HOME</p>
						<a href="/shop/travel" class="card-cta">SHOP NOW</a>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<!-- Archive Banner Section -->
<section class="archive-banner">
	<div class="archive-image">
		<img src="/img/the-archive.jpg" alt="The Archive" />
		<div class="archive-content">
			<p class="archive-intro">THE GEAR THAT GOT US HERE.</p>
			<h2 class="archive-title">THE ARCHIVE</h2>
			<p class="archive-text">UP TO 70% OFF</p>
			<a href="/archive" class="archive-cta">EXPLORE THE ARCHIVE</a>
		</div>
	</div>
</section>

<!-- Feature Cards Section -->
<section class="feature-cards">
	<div class="cards-container">
		<div class="feature-card">
			<div class="card-image-wrapper">
				<img src="/img/ventra.jpg" alt="Ventra" />
				<div class="card-overlay">
					<div class="card-text">
						<h3 class="card-title">VENTRA™</h3>
						<p class="card-description">MOVES LIKE AIR. FEELS LIKE NOTHING.</p>
						<a href="/shop/urban" class="card-cta">SHOP NOW</a>
					</div>
				</div>
			</div>
		</div>

		<div class="feature-card">
			<div class="card-image-wrapper">
				<img src="/img/evolution.jpg" alt="Evolution" />
				<div class="card-overlay">
					<div class="card-text">
						<h3 class="card-title">EVOLUTION™</h3>
						<p class="card-description">TOUGH. TECHNICAL. TIMELESS.</p>
						<a href="/shop/outdoor" class="card-cta">SHOP NOW</a>
					</div>
				</div>
			</div>
		</div>

		<div class="feature-card">
			<div class="card-image-wrapper">
				<img src="/img/breezelinen.jpg" alt="Breezelinen" />
				<div class="card-overlay">
					<div class="card-text">
						<h3 class="card-title">BREEZELINEN™</h3>
						<p class="card-description">LINEN, LEVELED UP</p>
						<a href="/shop/travel" class="card-cta">SHOP NOW</a>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<!-- Headers Section -->
<section class="headers-section">
	<div class="headers-container">
		<div class="section-header">PACK LIGHT.</div>
		<div class="section-header">MOVE FAST.</div>
		<div class="section-header">CARE LESS.</div>
		<div class="section-header">THAT’S WHERE THE BEST SHIT HAPPENS.</div>
		<div class="section-header">THIS IS WHY WE GO.</div>
		<div class="section-header">NOT TO ESCAPE LIFE - BUT TO ACTUALLY FEEL IT.</div>
	</div>
</section>

<style lang="scss">
	.video-hero {
		position: relative;
		height: 100vh;
		overflow: hidden;

		.hero-video {
			position: absolute;
			top: 0;
			left: 0;
			width: 100%;
			height: 100%;
			object-fit: cover;
		}

		.hero-overlay {
			position: absolute;
			inset: 0;
			display: flex;
			align-items: center;
			justify-content: space-between;
			padding: 0 2rem;
			text-transform: uppercase;

			@media (min-width: 1024px) {
				padding: 0 4rem;
			}

			@media (max-width: 768px) {
				flex-direction: column;
				align-items: center;
				justify-content: flex-end;
				padding: 0 2rem 2rem 2rem;
				text-align: center;
			}

			.hero-left {
				color: white;
				max-width: 28rem;

				.hero-text {
					line-height: 1.6;

					&:last-child {
						margin-bottom: 0.5rem;
					}
				}

				.hero-version {
					@media (max-width: 768px) {
						margin-top: 0.5rem;
					}
				}
			}

			.hero-right {
				.shop-now-link {
					color: white;
					font-size: 0.9rem;
					text-decoration: none;
					position: relative;

					&::after {
						content: '';
						position: absolute;
						bottom: -2px;
						left: 0;
						width: 100%;
						height: 1px;
						background-color: currentColor;
						transform-origin: left;
						transition: transform 0.3s ease;
					}

					&:hover::after {
						transform: scaleX(0);
					}
				}
			}
		}
	}

	// Product Carousel Section
	.product-carousel {
		padding: 4rem 0;
		max-width: 1200px;
		margin: 0 auto;
		padding-left: 2rem;
		padding-right: 2rem;

		.carousel-header {
			display: flex;
			justify-content: space-between;
			align-items: center;
			margin-bottom: 2rem;

			.carousel-title {
				font-size: 1.5rem;
				font-weight: bold;
				text-transform: uppercase;
				letter-spacing: 1px;
			}

			.carousel-controls {
				display: flex;
				gap: 0.5rem;

				@media (max-width: 768px) {
					display: none;
				}

				.carousel-arrow {
					background: none;
					border: 1px solid #ddd;
					border-radius: 50%;
					width: 40px;
					height: 40px;
					display: flex;
					align-items: center;
					justify-content: center;
					cursor: pointer;
					transition: all 0.3s ease;

					&:hover:not(:disabled) {
						border-color: #000;
					}

					&:disabled {
						opacity: 0.3;
						cursor: not-allowed;
					}

					:global(svg) {
						width: 20px;
						height: 20px;
					}
				}
			}
		}

		.carousel-container {
			overflow: hidden;
			width: 100%;

			@media (max-width: 768px) {
				overflow-x: auto;
				overflow-y: hidden;
				-webkit-overflow-scrolling: touch;
				scrollbar-width: none;
				-ms-overflow-style: none;

				&::-webkit-scrollbar {
					display: none;
				}
			}

			.carousel-track {
				display: flex;
				transition: transform 0.4s ease;
				gap: 1rem;

				@media (max-width: 768px) {
					transform: none !important; // Disable transform on mobile
					gap: 1rem;
					padding-right: 2rem; // Add padding for last item
				}

				.product-card {
					flex: 0 0 calc(20% - 1rem); // Shows 5 cards
					min-width: 200px;
					padding: 1rem;

					@media (max-width: 1024px) {
						flex: 0 0 calc(33.333% - 0.67rem); // Shows 3 cards on tablet
					}

					@media (max-width: 768px) {
						flex: 0 0 200px; // Fixed width for horizontal scroll
						min-width: 200px;
					}

					.product-image {
						width: 100%;
						height: 280px;
						overflow: hidden;
						margin-bottom: 1rem;

						img {
							width: 100%;
							height: 100%;
							object-fit: cover;
							transition: opacity 0.3s ease;
						}
					}

					.product-info {
						padding: 0;

						.product-title {
							font-size: 0.9rem;
							font-weight: 500;
							letter-spacing: 0.5px;
							margin-bottom: 0.5rem;
							line-height: 1.4;
						}

						.product-price {
							font-size: 0.9rem;
							font-weight: 500;
							margin-bottom: 0.75rem;
							color: #999;
						}

						.color-variations {
							display: flex;
							gap: 0.5rem;
							align-items: center;

							.color-dot {
								width: 16px;
								height: 16px;
								border-radius: 50%;
								border: 1px solid #e5e7eb;
								cursor: pointer;
								transition: all 0.2s ease;

								&:hover {
									transform: scale(1.1);
								}

								&.active {
									border: 2px solid #000;
									box-shadow:
										0 0 0 2px white,
										0 0 0 4px #999;
									border: none;
								}
							}
						}
					}
				}
			}
		}

		.view-all {
			text-align: center;
			margin-top: 2rem;
			font-size: 0.9rem;
			text-transform: uppercase;

			@media (max-width: 768px) {
				text-align: left;
				padding-left: 1rem;
			}

			a {
				text-decoration: none;
				color: #000;
				cursor: pointer;
				position: relative;

				&::after {
					content: '';
					position: absolute;
					bottom: -2px;
					left: 0;
					width: 100%;
					height: 1px;
					background-color: currentColor;
					transform-origin: left;
					transition: transform 0.3s ease;
				}

				&:hover::after {
					transform: scaleX(0);
				}
			}
		}
	}

	// Responsive adjustments for carousel
	@media (max-width: 1024px) {
		.product-carousel {
			.carousel-container .carousel-track {
				.product-card {
					.product-image {
						height: 240px;
					}
				}
			}
		}
	}

	@media (max-width: 768px) {
		.product-carousel {
			padding-left: 1rem;
			padding-right: 1rem;

			.carousel-header {
				.carousel-title {
					font-size: 1.25rem;
				}
			}

			.carousel-container .carousel-track {
				.product-card {
					.product-image {
						height: 200px;
					}

					.product-info {
						.product-title {
							font-size: 0.8rem;
						}

						.product-price {
							font-size: 0.9rem;
						}
					}
				}
			}
		}
	}

	// Hero Banner Section
	.hero-banner {
		margin: 4rem 0;

		.banner-image {
			position: relative;
			height: 115vh;
			min-height: 400px;
			overflow: hidden;

			img {
				width: 100%;
				height: 100%;
				object-fit: cover;
			}

			.banner-content {
				position: absolute;
				bottom: 0;
				left: 0;
				right: 0;
				display: flex;
				flex-direction: column;
				align-items: center;
				text-align: center;
				padding: 3rem 2rem;
				background: linear-gradient(transparent, rgba(0, 0, 0, 0.3));
				color: white;

				.banner-title {
					font-size: 1.5rem;
					font-weight: bold;
					margin-bottom: 0.5rem;
					max-width: 600px;

					@media (max-width: 768px) {
						font-size: 1.25rem;
					}
				}

				.banner-text {
					font-size: 0.9rem;
					margin-bottom: 1.5rem;
					line-height: 1.6;
					max-width: 550px;
				}

				.banner-cta {
					color: white;
					font-size: 0.9rem;
					text-decoration: none;
					text-transform: uppercase;
					position: relative;

					&::after {
						content: '';
						position: absolute;
						bottom: -2px;
						left: 0;
						width: 100%;
						height: 1px;
						background-color: currentColor;
						transform-origin: left;
						transition: transform 0.3s ease;
					}

					&:hover::after {
						transform: scaleX(0);
					}
				}
			}
		}
	}

	// Feature Cards Section
	.feature-cards {
		padding: 4rem 0;

		.cards-container {
			max-width: 1200px;
			margin: 0 auto;
			padding: 0 2rem;
			display: grid;
			grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
			gap: 2rem;

			@media (max-width: 768px) {
				grid-template-columns: 1fr;
				gap: 1.5rem;
			}

			.feature-card {
				.card-image-wrapper {
					position: relative;
					height: 550px;
					overflow: hidden;
					cursor: pointer;

					img {
						width: 100%;
						height: 100%;
						object-fit: cover;
						transition: transform 0.3s ease;
					}

					.card-overlay {
						position: absolute;
						inset: 0;
						background: linear-gradient(
							transparent 40%,
							rgba(0, 0, 0, 0.3) 70%,
							rgba(0, 0, 0, 0.6) 100%
						);
						display: flex;
						flex-direction: column;
						justify-content: center;
						align-items: center;
						padding: 2rem;

						.card-text {
							text-align: center;
							width: 100%;
							color: white;
							display: flex;
							flex-direction: column;
							height: 100%;

							.card-title {
								font-size: 1.5rem;
								font-weight: bold;
								margin-bottom: 0.75rem;
								margin-top: auto;
							}

							.card-description {
								font-size: 0.9rem;
								line-height: 1.5;
								opacity: 0.9;
							}

							.card-cta {
								color: white;
								font-size: 0.9rem;
								text-decoration: none;
								text-transform: uppercase;
								position: relative;
								margin-top: auto;
								align-self: center;

								&::after {
									content: '';
									position: absolute;
									bottom: -2px;
									left: 0;
									width: 100%;
									height: 1px;
									background-color: currentColor;
									transform-origin: left;
									transition: transform 0.3s ease;
								}

								&:hover::after {
									transform: scaleX(0);
								}
							}
						}
					}

					&:hover {
						img {
							transform: scale(1.05);
						}
					}
				}
			}
		}
	}

	// Archive Banner Section
	.archive-banner {
		margin: 4rem 0;

		.archive-image {
			position: relative;
			height: 115vh;
			min-height: 400px;
			overflow: hidden;

			img {
				width: 100%;
				height: 100%;
				object-fit: cover;
			}

			.archive-content {
				position: absolute;
				bottom: 0;
				left: 0;
				right: 0;
				display: flex;
				flex-direction: column;
				align-items: center;
				text-align: center;
				padding: 3rem 2rem;
				background: linear-gradient(transparent, rgba(0, 0, 0, 0.4));
				color: white;

				.archive-intro {
					font-size: 1rem;
					font-weight: 400;
					opacity: 0.9;
					text-transform: uppercase;
					letter-spacing: 1px;

					@media (max-width: 768px) {
						font-size: 0.9rem;
					}
				}

				.archive-title {
					font-size: 1.5rem;
					font-weight: 600;
					max-width: 600px;
					margin: 0;

					@media (max-width: 768px) {
						font-size: 1.25rem;
					}
				}

				.archive-text {
					line-height: 1.6;
					max-width: 500px;
					opacity: 0.95;

					@media (max-width: 768px) {
						font-size: 0.9rem;
					}
				}

				.archive-cta {
					color: white;
					font-size: 0.9rem;
					text-decoration: none;
					position: relative;

					&::after {
						content: '';
						position: absolute;
						bottom: -2px;
						left: 0;
						width: 100%;
						height: 1px;
						background-color: currentColor;
						transform-origin: left;
						transition: transform 0.3s ease;
					}

					&:hover::after {
						transform: scaleX(0);
					}
				}
			}
		}
	}

	.headers-section {
		padding-bottom: 4rem;

		.headers-container {
			display: flex;
			flex-direction: column;
			align-items: center;
			justify-content: center;
			height: 100%;
			gap: 0.5rem;
			font-size: 1.5rem;
			font-weight: bold;
			text-align: center;

			@media (max-width: 768px) {
				font-size: 1.25rem;
				max-width: 400px;
				margin: 0 auto;
			}
		}
	}
</style>
