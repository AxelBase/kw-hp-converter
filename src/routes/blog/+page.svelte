<script lang="ts">
    import { base } from '$app/paths';
    import { fade, fly } from 'svelte/transition';

    const posts = [
        { 
            href: '/blog/posts/post1',
            title: 'Mechanical Horsepower vs Kilowatts', 
            category: 'Engineering',
            description: 'A clear explanation of the exact conversion factor and why this specific value matters for accurate calculations.' 
        },
        { 
            href: '/blog/posts/post2',
            title: 'Live Bidirectional Conversion', 
            category: 'Feature',
            description: 'Explore the real-time mechanism that instantly converts between kW and hp while maintaining high precision.' 
        },
        { 
            href: '/blog/posts/post3',
            title: 'Why Default to 2 Decimal Places', 
            category: 'UX Design',
            description: 'Practical reasons for standard rounding and when higher precision becomes essential for technical data.' 
        },
        { 
            href: '/blog/posts/post4',
            title: 'Precision Mode: 20 Decimals', 
            category: 'Technical',
            description: 'How our converter handles full 20-decimal accuracy and preserves trailing zeros for engineering applications.' 
        },
        { 
            href: '/blog/posts/post5',
            title: 'The Exact Factor Explained', 
            category: 'Math',
            description: 'A deep dive into 0.74569987158227022 and its origin in the definition of mechanical horsepower.' 
        },
        { 
            href: '/blog/posts/post6',
            title: 'Best Practices for Accuracy', 
            category: 'Guide',
            description: 'Tips for using copy buttons and precision mode to get the most reliable results for your project.' 
        },
        { 
            href: '/blog/posts/post7',
            title: 'Common Power Unit FAQs', 
            category: 'FAQ',
            description: 'Differences between mechanical, metric, and electric horsepower, and how to choose the right one.' 
        }
    ];
</script>

<svelte:head>
    <title>Blog | kW to hp Converter Insights</title>
    <meta name="description" content="Technical explanations about power conversion and precision." />
</svelte:head>

<div class="container py-5">
    <header class="blog-header text-center mb-5" in:fade={{ duration: 800 }}>
        <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-green)">
            Converter Insights
        </h1>
        <p class="subtitle mx-auto">
            Technical articles and best practices for accurate power conversion. 
            Learn how we handle precision, real-time updates, and high-accuracy engineering calculations.
        </p>
    </header>

    <div class="row g-4">
        {#each posts as post, i}
            <div class="col-md-6 col-lg-4" in:fly={{ y: 20, delay: i * 100, duration: 600 }}>
                <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
                    <div class="card-body p-4 d-flex flex-column">
                        <div class="d-flex justify-content-between align-items-center mb-3">
                            <span class="badge rounded-pill category-tag">{post.category}</span>
                            <small class="text-muted">5 min read</small>
                        </div>
                        <h2 class="post-title h4 mb-3">{post.title}</h2>
                        <p class="post-description flex-grow-1 mb-4">{post.description}</p>
                        <div class="read-more mt-auto">
                            <span>Read Article</span>
                            <i class="bi bi-arrow-right"></i>
                        </div>
                    </div>
                </a>
            </div>
        {/each}
    </div>
</div>

<style>
    .subtitle {
        font-size: 1.15rem;
        color: #6c757d;
        max-width: 800px;
        line-height: 1.6;
    }

    .post-card {
        border: 1px solid rgba(66, 70, 50, 0.1);
        border-radius: 20px;
        background: white;
        transition: all 0.3s cubic-bezier(0.165, 0.84, 0.44, 1);
        overflow: hidden;
    }

    .post-card:hover {
        transform: translateY(-8px);
        box-shadow: 0 15px 35px rgba(66, 70, 50, 0.12);
        border-color: var(--brand-green);
    }

    .category-tag {
        background-color: var(--brand-light);
        color: var(--brand-green);
        font-weight: 600;
        padding: 0.5em 1em;
        font-size: 0.75rem;
        text-transform: uppercase;
        letter-spacing: 0.5px;
    }

    .post-title {
        color: #2d2e28;
        font-weight: 700;
        line-height: 1.3;
        transition: color 0.2s ease;
    }

    .post-card:hover .post-title {
        color: var(--brand-green);
    }

    .post-description {
        color: #666;
        font-size: 0.95rem;
        line-height: 1.5;
    }

    .read-more {
        color: var(--brand-green);
        font-weight: 700;
        display: flex;
        align-items: center;
        gap: 8px;
        font-size: 0.9rem;
    }

    .read-more i {
        transition: transform 0.3s ease;
    }

    .post-card:hover .read-more i {
        transform: translateX(5px);
    }

    /* Bootstrap-like row adjustment for the grid */
    .row {
        --bs-gutter-x: 1.5rem;
        --bs-gutter-y: 1.5rem;
    }
</style>