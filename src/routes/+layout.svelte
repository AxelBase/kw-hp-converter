<script lang="ts">
    import "../app.css";
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';
    
    const currentYear = new Date().getFullYear();
    let isDropdownOpen = false;
    
    function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
    function closeDropdown() { isDropdownOpen = false; }
    
    function clickOutside(node: HTMLElement) {
        const handleClick = (event: MouseEvent) => {
            if (node && !node.contains(event.target as Node)) {
                node.dispatchEvent(new CustomEvent('click_outside'));
            }
        };
        document.addEventListener('click', handleClick, true);
        return {
            destroy() { document.removeEventListener('click', handleClick, true); }
        };
    }
</script>

<header class="header-container sticky-top">
    <nav class="custom-navbar container d-flex justify-content-between align-items-center mt-3 px-4 py-2 shadow-sm">
        <div class="d-flex align-items-center gap-4">
            <a href="{base}/" class="d-flex align-items-center text-decoration-none">
                <img src="{base}/AxelLab-Logo.ico" alt="Logo" style="height: 40px;" class="logo-img me-3" />
                <span class="brand-text">AxelBase</span>
            </a>

            <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
                <button 
                    class="bmac-button d-flex align-items-center gap-2 text-white border-0 px-4 py-2 rounded-pill shadow-sm"
                    on:click={toggleDropdown}
                    aria-label="Support options"
                >
                    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
                    </svg>
                    <span class="d-none d-sm-inline fw-semibold">Buy me a Coffee</span>
                    <span class="d-sm-none fw-semibold">Coffee</span>
                </button>

                {#if isDropdownOpen}
                    <div class="bmac-dropdown mt-2" transition:fly={{ y: -10, duration: 250 }}>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
                            <span class="amount">$3</span> One Coffee
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
                            <span class="amount">$5</span> Two Coffees
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
                            <span class="amount">$10</span> Three Coffees
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown} class="custom-amount">
                            Custom Amount
                        </a>
                        <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee" on:click={closeDropdown} class="custom-amount">
                            Buy via Crypto (Bitcoin)
                        </a>
                    </div>
                {/if}
            </div>
        </div>

        <ul class="d-none d-lg-flex align-items-center gap-2 m-0 list-unstyled">
            <li><a class="nav-link-custom" href="{base}/">Home</a></li>
            <li><a class="nav-link-custom" href="{base}/#about">About</a></li>
            <li><a class="nav-link-custom" href="{base}/#how-to-use">How to Use</a></li>
            <li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
            <li><a class="nav-link-custom" href="{base}/blog">Blog</a></li>
        </ul>
    </nav>
</header>

<main>
    <slot />
</main>

<footer class="footer-container mb-4">
    <div class="custom-footer container d-flex flex-column flex-md-row justify-content-between align-items-center text-white small px-4 py-3 shadow-sm">
        <p class="m-0 opacity-90">© {currentYear} AxelBase Kilowatts to Horsepower Converter</p>
        <div class="d-flex gap-4 mt-3 mt-md-0">
            <a href="{base}/privacy" class="footer-link">Privacy Policy</a>
            <a href="{base}/terms" class="footer-link">Terms & Conditions</a>
        </div>
    </div>
</footer>

<style>
    /* --- Header Styles --- */
    .header-container {
        z-index: 1100;
        pointer-events: none;
    }

    .custom-navbar {
        pointer-events: auto;
        background: rgba(255, 255, 255, 0.85);
        backdrop-filter: blur(12px);
        -webkit-backdrop-filter: blur(12px);
        border: 1px solid rgba(255, 255, 255, 0.4);
        border-radius: 100px;
        max-width: 95%;
        transition: all 0.3s ease;
    }

    .custom-navbar:hover {
        background: rgba(255, 255, 255, 0.95);
        box-shadow: 0 12px 40px rgba(66, 70, 50, 0.12) !important;
    }

    .logo-img {
        transition: transform 0.3s ease;
    }

    .logo-img:hover {
        transform: rotate(10deg) scale(1.1);
    }

    .brand-text {
        font-weight: 700;
        font-size: 1.6rem;
        color: var(--brand-green);
        font-family: 'Poppins', sans-serif;
        letter-spacing: -0.5px;
    }

    .nav-link-custom {
        color: #444;
        font-weight: 600;
        font-size: 0.95rem;
        text-decoration: none;
        padding: 8px 16px;
        border-radius: 50px;
        transition: all 0.2s ease;
    }

    .nav-link-custom:hover {
        color: var(--brand-green);
        background: var(--brand-light);
    }

    /* --- BMAC Button & Dropdown --- */
    .bmac-button {
        background: var(--brand-green);
        font-size: 0.9rem;
        transition: var(--transition-smooth);
        cursor: pointer;
    }

    .bmac-button:hover {
        background: var(--brand-green-hover);
        transform: translateY(-2px) scale(1.05);
        box-shadow: 0 8px 20px rgba(66, 70, 50, 0.3) !important;
    }

    .bmac-dropdown {
        position: absolute;
        top: 120%;
        left: 50%;
        transform: translateX(-50%);
        width: 260px;
        background: white;
        border-radius: 24px;
        box-shadow: 0 15px 45px rgba(66, 70, 50, 0.18);
        overflow: hidden;
        border: 1px solid rgba(66, 70, 50, 0.08);
        z-index: 1000;
    }

    .bmac-dropdown a {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 14px 22px;
        color: #333;
        text-decoration: none;
        font-size: 0.98rem;
        transition: all 0.25s ease;
    }

    .bmac-dropdown a:hover {
        background: var(--brand-light);
        color: var(--brand-green);
        padding-left: 30px;
    }

    .bmac-dropdown .amount {
        font-weight: 700;
        color: var(--brand-green);
        font-size: 1.1rem;
    }

    .bmac-dropdown .custom-amount {
        font-weight: 600;
        color: var(--brand-green);
        border-top: 1px solid #eee;
        justify-content: center !important;
    }

    /* --- Bubbly Footer Styles --- */
    .footer-container {
        margin-top: 5rem;
    }

    .custom-footer {
        background: var(--brand-green);
        border-radius: 100px; /* Bubbly pill shape */
        max-width: 95%;
        border: 1px solid rgba(255, 255, 255, 0.1);
        transition: transform 0.3s ease;
    }

    .custom-footer:hover {
        transform: translateY(-3px);
    }

    .footer-link {
        color: rgba(255, 255, 255, 0.8);
        text-decoration: none;
        font-weight: 500;
        transition: all 0.2s ease;
        padding: 4px 12px;
        border-radius: 50px;
    }

    .footer-link:hover {
        color: #fff;
        background: rgba(255, 255, 255, 0.1);
        text-decoration: none;
    }

    .opacity-90 {
        opacity: 0.9;
    }

    @media (max-width: 768px) {
        .custom-footer {
            border-radius: 25px; /* Softer corners for mobile stacking */
            padding: 2rem 1rem !important;
        }
    }
</style>