# Overview

This is a simple static website written in Russian, featuring a company presentation with sections for "About Us", "Services", and "Contact". The site uses modern CSS styling with a gradient header design and responsive layout principles. It appears to be a basic business website template that could be used for various types of companies or services.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Pure HTML/CSS static site**: No JavaScript frameworks or build tools, keeping the architecture simple and lightweight
- **Semantic HTML structure**: Uses proper HTML5 semantic elements like `<header>`, `<main>`, `<section>`, and `<nav>` for better accessibility and SEO
- **CSS-only styling**: All visual design handled through a single external stylesheet without any JavaScript dependencies
- **Mobile-first responsive design**: Uses modern CSS techniques like flexbox and CSS Grid for responsive layouts

## Layout Structure
- **Container-based layout**: Consistent max-width container (1200px) with centered content and consistent padding
- **Section-based organization**: Content organized into distinct sections with consistent styling patterns
- **Navigation system**: Simple anchor-based navigation for single-page scrolling experience

## Styling Approach
- **CSS Reset included**: Eliminates browser default styling inconsistencies
- **Modern CSS features**: Utilizes CSS Grid, Flexbox, and CSS gradients for modern visual design
- **Typography hierarchy**: Consistent font sizing and spacing using system fonts for better performance
- **Color scheme**: Purple gradient theme with professional color palette

# External Dependencies

## Fonts
- **System fonts**: Uses web-safe system font stack ('Segoe UI', Tahoma, Geneva, Verdana, sans-serif) - no external font loading required

## No External Services
- **Fully self-contained**: No external APIs, CDNs, or third-party services
- **No build process**: Direct HTML/CSS files that can be served from any static web server
- **No database**: All content is hardcoded in HTML

## Deployment Ready
- **Static hosting compatible**: Can be deployed to any static hosting service (GitHub Pages, Netlify, Vercel, etc.)
- **No server-side dependencies**: Pure client-side code with no backend requirements