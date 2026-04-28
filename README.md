# GreenPulse — Renewable Energy Portal

GreenPulse is an interactive, educational web portal dedicated to the renewable energy landscape in India. It empowers users to explore solar, wind, and biogas solutions, calculate potential savings, and learn about government subsidy schemes.

## 🚀 Features

- **Interactive Energy Modules:** Dedicated pages for Solar, Wind, and Biogas.
- **ROI Calculators:** Built-in tools to estimate costs, savings, and payback periods for your specific usage.
- **Government Schemes:** A comprehensive guide to central and state government renewable energy subsidies.
- **Success Stories:** Real-world examples of renewable energy implementation across India.
- **Responsive Design:** Fully optimized for mobile and desktop screens.

## 🛠️ Tech Stack

This project is built using pure, vanilla technologies for maximum portability and speed:
- **HTML5:** Semantic structure.
- **CSS3:** Custom styles, Flexbox, CSS Grid, and CSS Animations.
- **JavaScript:** Logic for page navigation, interactive tabs, and real-time calculator math.

## 📦 How to Run Locally

Since this is a static site, you don't need a complex build environment:

1. Clone or download this repository.
2. Ensure your main file is named `index.html` (all lowercase).
3. Open `index.html` in any modern web browser.

## 🌐 Deployment (GitHub Pages)

To publish this project on GitHub Pages:

1. **Rename the file:** Ensure your file is named `index.html` in the root directory of your repository.
2. **Push to GitHub:** Upload your file to your GitHub repository.
3. **Enable Pages:**
   - Go to your repository **Settings**.
   - Navigate to the **Pages** tab in the left sidebar.
   - Under **Build and deployment > Source**, ensure "Deploy from a branch" is selected.
   - Select the `main` (or `master`) branch and the `/ (root)` folder.
   - Click **Save**.
4. Your site will be live at `https://yourusername.github.io/your-repository-name/` within a minute.

## 💡 How it works
- **Calculators:** The `calcSolar()`, `calcWind()`, and `calcBiogas()` functions in the script section update the DOM dynamically whenever a user moves a slider.
- **Navigation:** The `showPage()` function toggles CSS classes to switch between different sections of the application without needing a full page reload.

## 📄 License
This project is open-source and free to use for educational purposes.
