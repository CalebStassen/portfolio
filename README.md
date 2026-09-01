# Caleb Stassen — résumé website

A responsive, dependency-free portfolio site built from Caleb's résumé. It works on GitHub Pages without a build step.

## Publish with GitHub Pages

1. Create a GitHub repository and upload the contents of this folder.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.

GitHub will provide the public URL after the first deployment finishes.

## Add the real GitHub profile later

The incorrect GitHub URL from the source résumé is intentionally not included. To add the real profile, add another link inside the `contact-actions` section near the bottom of `index.html`:

```html
<a href="https://github.com/REAL-USERNAME" target="_blank" rel="noreferrer">
  GitHub <span aria-hidden="true">↗</span>
</a>
```

## Edit the content

- Site content: `index.html`
- Colours and layout: `styles.css`
- Mobile menu and scroll effects: `script.js`
- Profile photo: `headshot.jpg`
- DomesDay FEA image: `dome-fea.png`
- DomesDay fabrication photo: `dome-machining.png`
