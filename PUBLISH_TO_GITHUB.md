# Publish this website with GitHub only

This project is configured so GitHub Actions performs the build. You do not need to open a terminal or run the project on your laptop.

1. Download `language-of-love-advanced-github-ready.zip` and extract it.
2. On GitHub, create a new **Public** repository named `language-of-love-3d-rose`.
3. In the empty repository, select **Add file → Upload files**.
4. Drag the contents of the extracted project folder into the upload area. Include the hidden `.github` folder and its `workflows/deploy.yml` file. Upload the `src` folder as well.
5. Commit the files to the `main` branch.
6. Open **Actions**. The **Build and deploy to GitHub Pages** workflow should start automatically. GitHub will install Three.js and Vite, then build the website.
7. In **Settings → Pages**, set the source to **GitHub Actions** if it is not already selected.
8. When the workflow's build and deploy jobs finish successfully, open the site URL shown in **Settings → Pages**.

Your address will look like:

`https://YOUR-GITHUB-USERNAME.github.io/language-of-love-3d-rose/`

Replace `YOUR-GITHUB-USERNAME` with your own GitHub username.

**Important:** Upload the extracted files and folders, not only the ZIP file. The `.github/workflows/deploy.yml` file is what tells GitHub to build and publish the site automatically.
