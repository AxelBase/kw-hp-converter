<!-- src/routes/privacy/+page.svelte -->
<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | kW to hp Converter</title>
	<meta name="description" content="Learn how the Kilowatts to Horsepower Converter protects your privacy with a complete no-data-collection approach." />
	<meta property="og:title" content="Privacy Policy | kW to hp Converter" />
	<meta property="og:description" content="Learn how the Kilowatts to Horsepower Converter protects your privacy with a complete no-data-collection approach." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
	<div class="breadcrumbs">
		<a href="{base}">Home</a>
		<span>/</span>
		<p>Privacy Policy</p>
	</div>

	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: April 18, 2026</p>

		<p>Welcome to the <strong>Kilowatts to Horsepower Converter</strong>, a simple, client-side web utility. This Privacy Policy explains our practices regarding any information related to your use of the tool. We are strongly committed to protecting user privacy and operate on a strict <strong>privacy-first principle</strong>.</p>

		<p>Because this converter runs entirely in your web browser, <strong>we do not collect, store, or process any personal data or conversion inputs</strong>. All calculations happen locally on your device.</p>

		<h2>Information We Do Not Collect</h2>
		<p>We do not collect any of the following:</p>
		<ul>
			<li><strong>Personal Identifiable Information (PII)</strong> — such as names, email addresses, or any contact details.</li>
			<li><strong>Usage Data</strong> — including IP addresses, browser type, device information, or location.</li>
			<li><strong>Conversion Data</strong> — any kilowatts or horsepower values you enter are processed locally and never transmitted.</li>
			<li><strong>Analytics or Tracking Data</strong> — we do not use cookies, Google Analytics, tracking pixels, or any monitoring tools.</li>
		</ul>

		<h2>How the Converter Works</h2>
		<p>When you enter a value in either the kilowatts or horsepower field, the conversion is performed instantly using JavaScript running in your browser. The tool uses the precise conversion factor of 0.74569987158227022 and applies formatting based on your chosen precision setting. <strong>No data leaves your device</strong> at any point. Features such as live updates, precision mode toggling, and copy buttons all operate locally.</p>

		<h2>Local Storage and Session Data</h2>
		<p>The browser may temporarily hold your current input values during your session for the purpose of live conversion. These values are cleared when you refresh the page or close the tab. We do not use any persistent storage or cookies.</p>

		<h2>Third-Party Services</h2>
		<p>This tool does not integrate any third-party services that collect data. It uses only standard web technologies and Bootstrap via CDN for styling. No external scripts track user behavior.</p>

		<h2>Data Security</h2>
		<p>Since we do not collect or store any data, there is no risk of data breaches from our side. We recommend that you follow standard security practices on your own device, such as using updated browsers and avoiding public networks when handling sensitive calculations.</p>

		<h2>Children’s Privacy</h2>
		<p>The converter is intended for general use and is not directed at children under the age of 13. We do not knowingly collect any information from children.</p>

		<h2>Changes to This Policy</h2>
		<p>We may update this Privacy Policy occasionally. Any changes will be posted on this page with a new effective date. Continued use of the tool after changes constitutes acceptance of the updated policy.</p>

		<h2>Contact Us</h2>
		<p>If you have any questions about this Privacy Policy, feel free to reach out via the contact information available on the main site.</p>

		<p class="italic-note">This Privacy Policy reflects our commitment to <strong>complete data privacy</strong>. By using the Kilowatts to Horsepower Converter, you acknowledge and agree to these practices.</p>
	</article>
</div>

<style>
	.post-layout {
		max-width: 800px;
		padding-top: 2rem;
		padding-bottom: 4rem;
	}
	.breadcrumbs {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		margin-bottom: 1.5rem;
		font-size: 0.9rem;
		color: var(--text-secondary);
	}
	.breadcrumbs {
		display: flex;
		align-items: center;
		gap: 0.6rem;
		margin-bottom: 2rem;
		font-size: 0.95rem;
		color: var(--text-secondary);
		padding: 0.75rem 1.25rem;
		background: var(--brand-light, #f8f9fa);
		border-radius: 8px;
		border: 1px solid var(--border-color, #e9ecef);
	}

	.breadcrumbs a {
		color: var(--accent-secondary, #198754);
		text-decoration: none;
		font-weight: 500;
		transition: color 0.2s ease;
	}

	.breadcrumbs a:hover {
		color: var(--accent-primary, #146c43);
		text-decoration: underline;
	}

	.breadcrumbs span {
		color: var(--text-secondary);
		font-weight: 400;
		margin: 0 0.2rem;
	}

	.breadcrumbs p {
		margin: 0;
		color: var(--text-secondary);
		font-weight: 500;
	}
	.prose {
		line-height: 1.8;
	}
	.prose .post-meta {
		color: var(--text-secondary);
		font-size: 0.9rem;
		margin-bottom: 2rem;
		border-bottom: 1px solid var(--border-color);
		padding-bottom: 1rem;
	}
	.prose h1, .prose h2 {
		color: var(--accent-secondary);
	}
	.prose h1 {
		font-size: 2.5rem;
		margin-bottom: 0.5rem;
	}
	.prose h2 {
		margin-top: 2.5rem;
		border-bottom: 1px solid var(--secondary-bg);
		padding-bottom: 0.5rem;
	}
	.prose p {
		color: var(--text-primary);
		margin-bottom: 1.25rem;
	}
	.prose ul {
		list-style-type: '→ ';
		padding-left: 1.5rem;
		color: var(--text-primary);
	}
	.prose ul li::marker {
		color: var(--accent-primary);
	}
	.prose ul li {
		padding-left: 0.5rem;
		margin-bottom: 0.5rem;
	}
	.prose .italic-note {
		font-style: italic;
		color: var(--text-secondary);
		text-align: center;
		margin-top: 3rem;
	}
</style>