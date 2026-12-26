# How Agrotrade works inside

[Back to the README](../README.md)

The project is built entirely with client-side technologies, with nothing to build.

*   **Core:** HTML5, CSS3, JavaScript (ES6)
*   **Styling:**
    *   `css/main.css`: Contains the primary layout and custom component styles for the application.
    *   `css/material-you/`: A collection of stylesheets that form a custom design system, including `button.css`, `fab.css`, `icon-button.css`, and `typography.css`.
*   **Dynamic Theming:**
    *   `js/material-you/monet.js`: The core script for generating the color palette.
    *   `js/material-you/chroma.min.js`: A library for color conversions and manipulations.
    *   `js/material-you/vibrant.min.js`: A library used to extract prominent colors from images, which can be used to power the theme dynamically (though the current implementation uses a hardcoded seed color).
*   **Structure:**
    *   **Root (`/*.html`):** Contains the main entry points of the app like `index.html`, `profile.html`, `search.html`, etc.
    *   **`/common`:** A directory housing shared sub-pages for features like login, product management, and profile sections.
    *   **`/css`:** Contains all application stylesheets.
    *   **`/js`:** Contains all application logic and theming scripts.
    *   **`/img`:** Stores static image assets like the logo.
