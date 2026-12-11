# Joselito Namoco — Email Campaign Specialist Portfolio

A responsive, static portfolio website built with HTML, CSS, and JavaScript. It is designed for GitHub Pages and does not require a build step, paid API, or third-party JavaScript package.

## Project files

- `index.html` — page structure and content
- `style.css` — responsive layout, visual design, and animations
- `script.js` — mobile navigation, active section states, and scroll reveals
- `README.md` — setup and deployment instructions

## Before publishing

Replace the placeholder contact details in `index.html`:

- `youremail@example.com`
- `https://www.linkedin.com/in/your-profile/`

The project cards are explicitly labeled fictional demonstrations and do not represent actual client work.

## Run locally

### Option 1: Open directly

1. Download or clone this project.
2. Open `index.html` in a browser.

For the most accurate local experience, serve the folder over a local web server.

### Option 2: Use Python

1. Install Python 3 if it is not already installed.
2. Open a terminal in the project folder.
3. Run:

   ```bash
   python -m http.server 8000
   ```

4. Visit `http://localhost:8000` in a browser.
5. Stop the server with `Ctrl+C`.

### Option 3: Use VS Code Live Server

1. Install the **Live Server** extension in VS Code.
2. Open the project folder.
3. Right-click `index.html` and choose **Open with Live Server**.

## Publish with GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the repository.
3. Open the repository on GitHub and go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. Wait for the deployment to finish. GitHub will show the public URL in the Pages settings.

If the repository is named `your-username.github.io`, the site will be available at:

```text
https://your-username.github.io/
```

For any other repository name, it will be available at:

```text
https://your-username.github.io/repository-name/
```

## Update the site

Edit the HTML, CSS, or JavaScript files, commit the changes, and push them to the `main` branch. GitHub Pages will publish the updated files automatically.
