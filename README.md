# Noah Cheruiyot Mutai — academic website

A responsive, original Quarto website prepared for GitHub Pages. The pages are ordinary Markdown/Quarto documents; no R or Python execution is required.

## Preview on Windows (or macOS/Linux)

1. Install the [Quarto CLI](https://quarto.org/docs/get-started/).
2. Extract the entire project folder and open it in VS Code, RStudio, or a terminal.
3. In the folder containing `_quarto.yml`, run:

   ```bash
   quarto preview
   ```

   Use `quarto render` to produce the static site in `_site/`.

## Publish with GitHub Pages

1. Review every page before putting the files in a **public** GitHub repository. The website contains selected academic information, a public-facing CV, and a published institutional email; it does not contain your original application's personal phone or private email.
2. Create a GitHub account or sign in. For your personal root site, create an empty public repository named **YOUR-GITHUB-USERNAME.github.io** (replace the uppercase token with your actual username).
3. From the project folder run, replacing YOUR-GITHUB-USERNAME:

   ```bash
   git init -b main
   git add .
   git commit -m "Create academic website"
   git remote add origin https://github.com/YOUR-GITHUB-USERNAME/YOUR-GITHUB-USERNAME.github.io.git
   git push -u origin main
   ```

   Alternatively upload the files with GitHub Desktop. Be sure to include the hidden `.github/workflows/publish.yml` folder, and do not upload the enclosing project folder itself.
4. In the GitHub repository, open **Settings → Pages**, choose **GitHub Actions** as the source, then go to **Actions** and run the "Render and deploy Quarto site" workflow. If the first automatic run occurred before Pages was enabled, rerun it after completing this step.
5. The URL will be `https://YOUR-GITHUB-USERNAME.github.io/` when the deployment succeeds. Subsequent commits to `main` trigger a rebuild and deployment.

The repository needs GitHub Pages enabled; the workflow grants only the permissions needed for Pages deployment.

## Maintain the site

| File | Edit this to update |
|---|---|
| `index.qmd` | Home and academic biography |
| `research.qmd` | Research areas, current work, funding |
| `publications.qmd` | Selected publications |
| `teaching.qmd` | Teaching modules |
| `cv.qmd` | Public online CV |
| `assets/noah-mutai-public-cv.pdf` | Downloadable public CV (replace when needed) |
| `contact.qmd` | Academic contact and links |
| `site-information.qmd` | Site and privacy information |
| `styles.css` | Colours, typography and responsive design |
| `_quarto.yml` | Navigation and site configuration |

When updating your publications, add new entries at the top of the relevant year and verify DOI metadata. The publication list is selected, not exhaustive; Google Scholar and ORCID link to your wider record.

## Before going public

- Confirm your preferred formal title. This version uses **Dr.** and "academic faculty" because your recent CV and public institutional profile use Lecturer; your preferred professorial title can be substituted after confirmation.
- Review your public institutional email and academic affiliations.
- Review the public CV and replace or expand it if desired; never upload the private job-application CV unless you intentionally want all its details to be public.
- Prepare any required legal notice/Impressum and privacy information applicable to your website before publication. The included site-information page is an informational draft, not a legal compliance assessment.
- A personal photograph has intentionally been omitted; add a photo you own or have permission to publish, if you wish.
- To use a custom domain later, register it separately and configure GitHub Pages' custom domain and DNS records once you own the domain. The starter workflow does not assume a purchased domain.

## Documentation

- Quarto: https://quarto.org/docs/publishing/github-pages.html
- GitHub Pages: https://docs.github.com/en/pages
- Custom domains: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
