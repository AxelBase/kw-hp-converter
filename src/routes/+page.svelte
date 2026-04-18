<script>
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';

    // State Variables
    let kw = '';
    let hp = '';
    let precisionMode = false;
    let kwCopied = false;
    let hpCopied = false;

    // Exact mechanical horsepower conversion factor
    const HP_TO_KW = 0.74569987158227022;

    // Helper: Format number based on mode
    function formatValue(value) {
        if (isNaN(value)) return '';
        const decimals = precisionMode ? 20 : 2;
        return value.toFixed(decimals);
    }

    // Logic: Update hp from kw
    function updateFromKw() {
        if (kw === '' || isNaN(Number(kw))) { 
            hp = ''; 
            return; 
        }
        hp = formatValue(Number(kw) / HP_TO_KW);
    }

    // Logic: Update kw from hp
    function updateFromHp() {
        if (hp === '' || isNaN(Number(hp))) { 
            kw = ''; 
            return; 
        }
        kw = formatValue(Number(hp) * HP_TO_KW);
    }

    // Toggle precision and refresh values
    function togglePrecision() {
        precisionMode = !precisionMode;
        if (kw !== '') updateFromKw();
        else if (hp !== '') updateFromHp();
    }

    // Clipboard Functionality
    async function copyToClipboard(value, field) {
        if (!value) return;
        try {
            await navigator.clipboard.writeText(value);
            if (field === 'kw') { 
                kwCopied = true; 
                setTimeout(() => kwCopied = false, 2000); 
            } else { 
                hpCopied = true; 
                setTimeout(() => hpCopied = false, 2000); 
            }
        } catch (err) {
            console.error('Failed to copy:', err);
        }
    }
</script>

<svelte:head>
	<title>Kilowatts to Horsepower Converter | Precise kW ↔ hp Live Tool</title>
	<meta name="description" content="Free online bidirectional kilowatts to horsepower converter with live updates, 2 or 20 decimal precision, and exact mechanical horsepower factor. Instant, accurate, and privacy-first." />
	<meta name="keywords" content="kilowatts to horsepower, kW to hp converter, hp to kW, power converter, mechanical horsepower, precise conversion" />
	
	<!-- Open Graph / GSC Meta Tags -->
	<meta property="og:title" content="Kilowatts to Horsepower Converter | Precise kW ↔ hp Live Tool" />
	<meta property="og:description" content="Free online bidirectional kilowatts to horsepower converter with live updates, 2 or 20 decimal precision, and exact mechanical horsepower factor." />
	<meta property="og:url" content="{base}/" />
	<meta property="og:type" content="website" />
	<meta property="og:image" content="{base}/AxelLab-Logo1.jpg" /> <!-- Add your image if available -->
	
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="Kilowatts to Horsepower Converter | Precise kW ↔ hp Live Tool" />
	<meta name="twitter:description" content="Free online bidirectional kilowatts to horsepower converter with live updates and high precision." />
</svelte:head>

<section id="home" class="py-5 min-vh-100 d-flex align-items-center">
    <div class="container" in:fade={{ duration: 800 }}>
        <div class="text-center mb-5">
            <h1 class="display-3 fw-bold mb-3" style="color: var(--brand-green)">
                Power Converter
            </h1>
            <p class="text-muted fs-5">Fast, accurate, and bubbly performance tracking.</p>
        </div>

        <div class="row justify-content-center">
            <div class="col-lg-6 col-md-8">
                <div class="card p-4 p-md-5">
                    <div class="d-flex justify-content-between align-items-center mb-4">
                        <span class="fw-bold text-uppercase small opacity-50">Conversion Engine</span>
                        <button 
                            on:click={togglePrecision} 
                            class="btn btn-bubbly {precisionMode ? 'btn-dark' : 'btn-outline-dark'} btn-sm"
                        >
                            {precisionMode ? '✓ High Precision' : 'Standard Precision'}
                        </button>
                    </div>

                    <div class="mb-4">
                        <label for="kw-input" class="form-label fw-bold small">Kilowatts (kW)</label>
                        <div class="input-group">
                            <input 
                                id="kw-input"
                                type="text" 
                                class="form-control form-control-lg" 
                                placeholder="0.00" 
                                bind:value={kw} 
                                on:input={updateFromKw} 
                            />
                            <button 
                                class="btn btn-outline-dark px-4" 
                                on:click={() => copyToClipboard(kw, 'kw')}
                                disabled={!kw}
                            >
                                {kwCopied ? '✓' : 'Copy'}
                            </button>
                        </div>
                    </div>

                    <div class="text-center my-2">
                        <div class="swap-icon">⇅</div>
                    </div>

                    <div class="mb-4">
                        <label for="hp-input" class="form-label fw-bold small">Horsepower (hp)</label>
                        <div class="input-group">
                            <input 
                                id="hp-input"
                                type="text" 
                                class="form-control form-control-lg" 
                                placeholder="0.00" 
                                bind:value={hp} 
                                on:input={updateFromHp} 
                            />
                            <button 
                                class="btn btn-outline-dark px-4" 
                                on:click={() => copyToClipboard(hp, 'hp')}
                                disabled={!hp}
                            >
                                {hpCopied ? '✓' : 'Copy'}
                            </button>
                        </div>
                    </div>

                    <div class="text-center">
                        <div class="info-pill">
                            1 hp = 0.7457 kW • {precisionMode ? '20 Decimals' : '2 Decimals'}
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="about" class="py-5 bg-white">
	<div class="container py-5">
		<div class="row justify-content-center">
			<div class="col-lg-10">
				<h2 class="display-5 fw-bold mb-4 text-center">About This Tool</h2>
				
				<p class="lead text-muted text-center mb-5" style="max-width: 720px; margin: 0 auto;">
					The Kilowatts to Horsepower Converter is a fast, accurate, and completely private web utility designed for engineers, technicians, students, and professionals who need reliable power unit conversions.
				</p>

				<p>This tool performs <strong>live bidirectional conversion</strong> between kilowatts (kW) and mechanical horsepower (hp) using the exact industry-standard factor of <strong>0.74569987158227022</strong>. Every calculation happens instantly in your browser with no data sent to any server, ensuring complete privacy.</p>

				<p>Unlike many online converters that use rounded approximations, this utility maintains full mathematical precision internally and offers two display modes: a clean <strong>2-decimal default</strong> for everyday use and a <strong>20-decimal Precision Mode</strong> for scientific and high-accuracy work. The interface is built with Bootstrap for excellent responsiveness across desktop and mobile devices.</p>

				<p>Key features include real-time updates as you type, one-click copy buttons for both fields, and a simple toggle between standard and high-precision output. The design prioritizes clarity with large monospace fonts for long decimal numbers and a minimal, distraction-free layout. This converter is ideal for automotive engineering, electrical system design, pump and motor sizing, energy audits, and technical documentation where accuracy matters.</p>

				<p>We believe in building tools that respect user privacy and deliver trustworthy results without unnecessary complexity. By running entirely client-side, the converter works offline once loaded and never tracks or stores any of your inputs or conversion history. It was created to fill the gap between overly simplistic rounded converters and complicated desktop software, providing a balanced solution that is both powerful and easy to use.</p>

				<p>Whether you are verifying motor specifications, comparing international documentation, or performing detailed efficiency calculations, this tool gives you confidence in every conversion. The combination of live bidirectional functionality, flexible precision control, and strong privacy protection makes it a practical daily companion for anyone working with power units.</p>

				<p class="text-center mt-5"><em>Built for precision. Designed for simplicity. Trusted for accuracy.</em></p>
			</div>
		</div>
	</div>
</section>

<!-- ==================== HOW TO USE SECTION ==================== -->
<section id="how-to-use" class="py-5">
	<div class="container py-5">
		<h2 class="display-5 fw-bold mb-5 text-center">How to Use the Converter</h2>
		
		<div class="row g-4 text-center">
			<div class="col-md-4">
				<div class="card p-4 h-100 border-0 shadow-sm">
					<div class="step-circle mb-3">1</div>
					<h3>Enter Your Value</h3>
					<p class="text-muted">Simply start typing a number in either the <strong>Kilowatts (kW)</strong> or <strong>Horsepower (hp)</strong> field. The tool supports both whole numbers and decimals.</p>
				</div>
			</div>
			<div class="col-md-4">
				<div class="card p-4 h-100 border-0 shadow-sm">
					<div class="step-circle mb-3">2</div>
					<h3>Watch Live Conversion</h3>
					<p class="text-muted">As you type, the opposite field updates instantly using the precise mechanical horsepower conversion factor. No buttons to press — conversion is fully live and bidirectional.</p>
				</div>
			</div>
			<div class="col-md-4">
				<div class="card p-4 h-100 border-0 shadow-sm">
					<div class="step-circle mb-3">3</div>
					<h3>Choose Precision Level</h3>
					<p class="text-muted">Use the toggle at the top to switch between the clean <strong>2-decimal default</strong> view and <strong>20-decimal Precision Mode</strong> for maximum accuracy including trailing zeros.</p>
				</div>
			</div>
		</div>

		<div class="row mt-5 justify-content-center">
			<div class="col-lg-8">
				<p class="text-center text-muted">Additional tips:</p>
				<ul class="list-unstyled text-center">
					<li><strong>Copy Results</strong> — Click the Copy button next to any field to instantly copy the current value to your clipboard.</li>
					<li><strong>Mobile Friendly</strong> — The large input fields and responsive design work smoothly on phones and tablets.</li>
					<li><strong>Offline Ready</strong> — Once the page loads, the converter works without an internet connection.</li>
				</ul>
				<p class="text-center mt-4"><em>Fast. Accurate. Private.</em></p>
			</div>
		</div>
	</div>
</section>

<!-- ==================== FAQ SECTION ==================== -->
<section id="faq" class="py-5 bg-white">
	<div class="container py-5">
		<h2 class="display-5 fw-bold mb-5 text-center">Frequently Asked Questions</h2>
		
		<div class="row justify-content-center">
			<div class="col-lg-9">
				<div class="accordion border-0" id="faqAccordion">

					<div class="accordion-item mb-3 border-0 shadow-sm rounded-4 overflow-hidden">
						<h2 class="accordion-header">
							<button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#q1">
								Is the conversion accurate?
							</button>
						</h2>
						<div id="q1" class="accordion-collapse collapse show">
							<div class="accordion-body">
								Yes. The tool uses the exact mechanical horsepower conversion factor of <strong>0.74569987158227022 kW per hp</strong>. This is the internationally recognized standard for mechanical horsepower used in automotive and industrial engineering.
							</div>
						</div>
					</div>

					<div class="accordion-item mb-3 border-0 shadow-sm rounded-4 overflow-hidden">
						<h2 class="accordion-header">
							<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#q2">
								What is Precision Mode and when should I use it?
							</button>
						</h2>
						<div id="q2" class="accordion-collapse collapse">
							<div class="accordion-body">
								Precision Mode displays results with <strong>20 decimal places</strong>, including trailing zeros. Use it for scientific calculations, laboratory work, or when you need maximum numerical fidelity. For everyday use, the default 2-decimal mode is usually sufficient and easier to read.
							</div>
						</div>
					</div>

					<div class="accordion-item mb-3 border-0 shadow-sm rounded-4 overflow-hidden">
						<h2 class="accordion-header">
							<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#q3">
								Does the tool store any of my data?
							</button>
						</h2>
						<div id="q3" class="accordion-collapse collapse">
							<div class="accordion-body">
								No. The entire converter runs <strong>100% client-side</strong> in your browser. None of your inputs, results, or usage data are sent to any server or stored by us.
							</div>
						</div>
					</div>

					<div class="accordion-item mb-3 border-0 shadow-sm rounded-4 overflow-hidden">
						<h2 class="accordion-header">
							<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#q4">
								Why does it default to 2 decimal places?
							</button>
						</h2>
						<div id="q4" class="accordion-collapse collapse">
							<div class="accordion-body">
								Most real-world power ratings and documentation use one or two decimal places. The default setting keeps the interface clean and readable while still delivering accurate results for practical applications.
							</div>
						</div>
					</div>

					<div class="accordion-item mb-3 border-0 shadow-sm rounded-4 overflow-hidden">
						<h2 class="accordion-header">
							<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#q5">
								Can I use this tool offline?
							</button>
						</h2>
						<div id="q5" class="accordion-collapse collapse">
							<div class="accordion-body">
								Yes. Once the page has loaded, the converter works completely offline because all calculations are performed locally by your browser.
							</div>
						</div>
					</div>

				</div>
			</div>
		</div>
	</div>
</section>
<style>
    /* Bubbly Components */
    .swap-icon {
        font-size: 1.5rem;
        color: var(--brand-green);
        background: var(--brand-light);
        width: 50px;
        height: 50px;
        line-height: 50px;
        border-radius: 50%;
        display: inline-block;
        box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        transition: transform 0.3s ease;
    }
    
    .swap-icon:hover {
        transform: rotate(180deg);
    }

    .info-pill {
        background: var(--brand-light);
        padding: 8px 20px;
        border-radius: 50px;
        font-size: 0.85rem;
        font-weight: 600;
        color: var(--brand-green);
        display: inline-block;
    }

    .step-circle {
        width: 40px;
        height: 40px;
        background: var(--brand-green);
        color: white;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        margin: 0 auto;
        font-weight: bold;
    }

    /* Bootstrap Accordion Overrides */
    .accordion-button:not(.collapsed) {
        background-color: var(--brand-light);
        color: var(--brand-green);
        box-shadow: none;
    }
    
    .accordion-button:focus {
        box-shadow: none;
        border-color: rgba(66, 70, 50, 0.1);
    }

    .btn-bubbly {
        border-radius: 50px;
        transition: all 0.3s ease;
    }

    /* Ensuring card visuals from app.css are respected */
    .card {
        border-radius: 24px;
    }
</style>