# Taha Arif · Engineering portfolio

[Website](https://tahaarif3.github.io/) · [Projects](https://tahaarif3.github.io/projects.html) · [Résumé](https://tahaarif3.github.io/resume.html)

Plain HTML, CSS and SVG. Open `index.html` to preview the site locally. There is no package manager, build command, JavaScript dependency or backend. The PDF loads only on the résumé page or when someone opens the direct link.

## Files

```text
tahaarif3.github.io/
  .nojekyll
  README.md
  index.html
  projects.html
  resume.html
  projects/
    motor-controller.html
    quadcopter.html
    trilliant.html
  templates/
    project.html
  assets/
    style.css
    mark.svg
    Taha-Arif-Resume.pdf
    illustrations/
      motor.svg
      quad.svg
      stm32.svg
    diagrams/
      motor.svg
      motor-mobile.svg
      quad.svg
      quad-mobile.svg
      stm32.svg
      stm32-mobile.svg
```

The illustrations are conceptual drawings. The diagrams show functional relationships and a high-level review process. They are independent of project photos, test plots and video.

## Deploy on GitHub Pages

1. Sign in to GitHub as `tahaarif3` and open [the repository](https://github.com/tahaarif3/tahaarif3.github.io). Use the existing repository. For a new account, create a public repository named `USERNAME.github.io`, substituting that account’s username.
2. Confirm that `index.html` sits at the top level of the `main` branch. If the site files are already there, skip the upload. For a fresh upload, unzip the source archive and select **Add file → Upload files**. Drag the contents of the extracted folder into GitHub, preserving the subfolders. Commit to `main`. Do not upload the ZIP or its outer folder as the website.
3. Open [Settings → Pages](https://github.com/tahaarif3/tahaarif3.github.io/settings/pages). Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose **main** and **/ (root)**. Click **Save** if the settings changed. The empty `.nojekyll` file tells GitHub to serve the static files directly.
5. Check [Actions](https://github.com/tahaarif3/tahaarif3.github.io/actions) for a successful Pages deployment. Open [the site](https://tahaarif3.github.io/) and test each project, the email link and both résumé buttons. Publication can take up to ten minutes.
6. For updates, edit the relevant files and commit to `main`. GitHub Pages republishes automatically. If a page returns 404, verify the branch, the root folder, lowercase `index.html`, exact filename capitalization and the most recent Pages run.

See GitHub’s [Pages quickstart](https://docs.github.com/en/pages/quickstart) and [publishing source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Update the site locally

For the first local checkout, run these commands in a directory where the repository has not already been cloned.

```sh
git clone https://github.com/tahaarif3/tahaarif3.github.io.git
cd tahaarif3.github.io
```

Open the HTML pages directly or run `python -m http.server 8000 --bind 127.0.0.1` in the repository and go to [localhost](http://127.0.0.1:8000/). Stop the preview with Ctrl+C. This preview server is optional. GitHub hosts the static files.

To publish a change to the home and projects pages, for example, review and commit just those files.

```sh
git status
git add index.html projects.html
git diff --cached
git commit -m "Update featured projects"
git push origin main
```

## Add a project

1. Copy [the project template](templates/project.html) into `projects/` with a descriptive lowercase filename ending in `.html`. These two directories have the same depth, so all relative paths keep working.
2. Remove the template’s `noindex` meta tag. Replace the bracketed text, including the title and description. Give a one-line goal, describe your contribution, report verified results with units and test conditions, then explain a technical lesson.
3. Add a diagram to `assets/diagrams/`. Uncomment the diagram block in the copy and replace `SLUG` with the filename stem. For a single diagram, remove the optional mobile source. Add alternative text that explains the signal path.
4. Use the optional plot, video and repository examples only when the actual materials are available. Remove any unused blocks. Keep employer work at a public, non-proprietary level.
5. In `projects.html`, copy a complete list item inside `<ul class="cards">`. Update the link, illustration, title, description and technology tags. If featuring it on the homepage, use the corresponding card in `index.html`, which uses an `h3` for its title. Keep the two current-work lists in sync.
6. Check the page on a small screen, follow every link and add all new files to the commit. The template itself stays outside the public navigation.

## Add a portrait, media or code links

- **Portrait.** Save a square, compressed image as `assets/taha.webp`. In `index.html`, replace the empty portrait element with the following markup.

```html
<div class="portrait">
  <img src="assets/taha.webp" width="480" height="480" alt="Taha Arif">
</div>
```

- **Photos, measurements and demos.** Create `assets/media/`. Copy the relevant commented examples from `templates/project.html` into the project’s media slot. Uncomment them and use real files, descriptive captions and accessible video captions where needed. Short MP4s with playback controls keep the initial page light. A GIF can use the image block.
- **Code.** Add a verified public GitHub URL in the project’s repository slot. Keep the link omitted for work that is private.
- **Résumé.** Replace `assets/Taha-Arif-Resume.pdf` with the approved PDF using the same filename. Both the direct link and embedded viewer will use it. Everything published in this repository, including contact details inside a PDF, is public.
- **Appearance.** Edit the color variables and content width at the top of `assets/style.css`. Card artwork lives in `assets/illustrations/`.
