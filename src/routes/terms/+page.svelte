<!-- src/routes/terms/+page.svelte -->
<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | kW to hp Converter</title>
	<meta name="description" content="Terms and Conditions for using the Kilowatts to Horsepower Converter web utility." />
	<meta property="og:title" content="Terms and Conditions | kW to hp Converter" />
	<meta property="og:description" content="Terms and Conditions for using the Kilowatts to Horsepower Converter web utility." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
	<div class="breadcrumbs">
		<a href="{base}">Home</a>
		<span>/</span>
		<p>Terms and Conditions</p>
	</div>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: April 18, 2026</p>

		<p>Welcome to the <strong>Kilowatts to Horsepower Converter</strong>. By accessing or using this web utility, you agree to be bound by these Terms and Conditions. Please read them carefully before using the tool.</p>

		<h2>1. Description of Service</h2>
		<p>The Kilowatts to Horsepower Converter is a free, client-side web tool that provides <strong>live bidirectional conversion</strong> between kilowatts (kW) and mechanical horsepower (hp) with optional precision settings. All calculations occur locally in your browser. The tool is provided <em>as is</em> without any warranty.</p>

		<h2>2. Acceptable Use</h2>
		<p>You may use the converter for personal, educational, or professional purposes. You agree not to misuse the tool, attempt to reverse-engineer it, or use it in any way that could harm its functionality or accessibility for others.</p>

		<h2>3. Accuracy of Results</h2>
		<p>The converter uses the precise mechanical horsepower conversion factor of <strong>0.74569987158227022</strong>. While we strive for mathematical accuracy, the tool is provided for informational and reference purposes only. Results should be verified for critical engineering or commercial applications. We are not responsible for any decisions or damages resulting from the use of converted values.</p>

		<h2>4. Privacy and Data</h2>
		<p>As detailed in our <a href="{base}/privacy">Privacy Policy</a>, this tool does not collect, store, or transmit any user data. All inputs and calculations remain on your device. By using the converter, you acknowledge and accept this no-data-collection approach.</p>

		<h2>5. Intellectual Property</h2>
		<p>The design, layout, and code of the Kilowatts to Horsepower Converter are the property of the developer. You may not copy, redistribute, or create derivative works without explicit permission, except for personal non-commercial use.</p>

		<h2>6. Limitation of Liability</h2>
		<p>To the fullest extent permitted by law, we disclaim all liability for any indirect, incidental, or consequential damages arising from your use of the tool. This includes any errors in conversion results or interruptions in service.</p>

		<h2>7. Modifications to the Tool</h2>
		<p>We reserve the right to modify, update, or discontinue the converter at any time without prior notice. Continued use after changes constitutes acceptance of the updated terms.</p>

		<h2>8. Governing Law</h2>
		<p>These Terms and Conditions are governed by the laws of the jurisdiction in which the developer resides. Any disputes shall be resolved in the appropriate courts of that jurisdiction.</p>

		<h2>9. Contact</h2>
		<p>If you have questions about these Terms and Conditions, please contact us through the main website.</p>

		<p class="italic-note">By using the <strong>Kilowatts to Horsepower Converter</strong>, you confirm that you have read, understood, and agree to these Terms and Conditions along with our Privacy Policy.</p>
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

	.prose .italic-note {
		font-style: italic;
		color: var(--text-secondary);
		text-align: center;
		margin-top: 3rem;
	}
</style>