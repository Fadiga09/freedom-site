# Freedom Mutepfe — The Restorative Sanctuary Website

This repository contains the source code for the Freedom Mutepfe website, a static site designed for SEO and to provide a calming, elegant online presence.

## About the Site

The website is built with plain HTML, CSS, and minimal JavaScript. It's structured for server-side rendering so that all content is immediately accessible to search engines. The aesthetic is "The Restorative Sanctuary," using Soft Sage accents, Warm Slate text, and a Parchment background.

## Key Features:

*   **SEO-First Design:** All content is in HTML, fully crawlable and indexable.
*   **Static Site Generation:** Easy to host on any static web host.
*   **Restorative Aesthetics:** Calm, elegant, and emotionally grounding.
*   **Core Pillars:** Understand, Regulate, Empower are central to the user journey.
*   **Key Pages:** Home, About, Books, Resources, Digital Store.
*   **Functional Elements:** Email capture form and simulated checkout overlay.
*   **Sanctuary AI Chatbot:** A simple, client-side AI for glossary terms (enhancement, not core content).

## Deployment Instructions

This site can be deployed to any static hosting provider (e.g., Netlify, Vercel, GitHub Pages, AWS S3).

### Local Development & Testing

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/freedommutepfe-site.git
    cd freedommutepfe-site
    ```
    *(Replace `yourusername/freedommutepfe-site` with your actual repository URL.)*

2.  **Serve the files locally:**
    *   **Using Python 3:**
        ```bash
        python -m http.server 8000
        ```
        Then open `http://localhost:8000` in your browser.
    *   **Using Node.js (install `serve` package globally if you don't have it):**
        ```bash
        npx serve .
        ```
        Then open `http://localhost:3000` (or the port indicated by `serve`).

    This will allow you to preview the site as it would appear to users and search engines, ensuring all content is rendered correctly.

### Deployment to Hosting Provider (e.g., Netlify)

1.  **Connect your Git repository** to your chosen hosting provider (Netlify, Vercel, GitHub Pages, etc.).
2.  **Configure Build Settings (if applicable):**
    *   For this static site, there's no build process needed. Just ensure the provider is set to publish from your main branch.
    *   **Netlify:** Connect Git repo, select main branch, and deploy. Forms might require `data-netlify="true"` attribute on the form tag in `index.html`.
    *   **GitHub Pages:** Go to Repository Settings > Pages, select `main` branch, and `/` (root) as the source.
3.  **Custom Domain & SSL:** Configure your custom domain and enable SSL (most providers do this automatically).
4.  **Sitemap & Robots.txt:** Ensure `sitemap.xml` and `robots.txt` are in the root of your repository. Submit your sitemap to Google Search Console.

## Contributing

Please follow standard Git workflows:
1.  Create a new branch for your changes: `git checkout -b feature/your-feature-name`
2.  Make your changes and commit them.
3.  Push your branch: `git push origin feature/your-feature-name`
4.  Create a Pull Request from your branch to `main`.

## Contact

For inquiries about the website or its content, please refer to the contact information on the Freedom Mutepfe website.

---
