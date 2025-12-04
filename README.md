# Omprakash D V — Personal Portfolio

This is a lightweight static portfolio site intended for showcasing college activities and projects. It was scaffolded to match the structure of a sample portfolio but with a distinct color theme and design.

Files added:
- `index.html` — main page with Home, About, Skills, Projects, Contact sections
- `css/style.css` — styles and responsive layout
- `js/main.js` — small scripts for mobile nav, smooth scroll, and demo contact form
- `profile.jpg` — profile image used in hero
- `resume.pdf` — resume PDF; linked from header and hero (opens in new tab)

How to run locally

1. Open the project folder.
2. Open `index.html` in your browser (double-click or right-click -> Open with).

Optional: serve with a simple local server (recommended for correct routing and features):

PowerShell (Windows):
```
python -m http.server 5500; Start-Process "http://localhost:5500"
```
Or, if you have Node installed:
```
npx http-server -p 5500
```

Deployment

- To deploy on GitHub Pages: create a repo, push the files to the `main` branch, then enable GitHub Pages from the repository settings (use root as the publishing source).

Customization

- Replace text, college name, and projects in `index.html`.
- Update colors in `css/style.css` using the CSS variables at the top.

Resume and profile image

- The `resume.pdf` file in the project root is linked from the header and the hero CTA. It will open in a new tab; users can download it from there.
- Replace `profile.jpg` with a higher-resolution image to change the hero portrait. Keep the filename `profile.jpg` to avoid updating the HTML.

Links

- LinkedIn: https://www.linkedin.com/in/omprakash-d-v-3790b52bb
- GitHub: https://github.com/omprakashdv-cloud
