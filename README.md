# setubazie.github.io

Personal research website of Setu Bazie Tagele, Ph.D., built with [Quarto](https://quarto.org) and hosted free on GitHub Pages.

## Go live (one-time, ~10 minutes)

1. On GitHub, create a **public** repository named exactly **`setubazie.github.io`**.
2. Upload everything in this folder to it, including the hidden `.github` folder. Either drag and drop on the GitHub website, or:
   ```bash
   git init && git add . && git commit -m "First version of website"
   git branch -M main
   git remote add origin https://github.com/setubazie/setubazie.github.io.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. Open the **Actions** tab and wait for "Publish website" to finish (~2 min). Your site is live at **https://setubazie.github.io**.

Every time you push a change, the site rebuilds automatically.

## Make it yours

| What | Where |
|---|---|
| Your photo | Replace `images/profile.jpg` (square photo works best) |
| Project figures | Replace `images/<project>-1.png` / `-2.png` (keep the names, or edit paths in `research.qmd`) |
| Project text | `research.qmd`, look for `TODO` |
| Papers | `publications.qmd`: copy a `::: {.pub}` block per paper |
| CV | Put your PDF at `files/CV_Setu_Tagele.pdf`; fill in education/experience in `cv.qmd` |
| Scholar / ResearchGate links | `_quarto.yml` and `index.qmd`: search for `TODO` |
| Colors and fonts | `styles.scss` |

## Preview on your own computer (optional)

Install Quarto from https://quarto.org/docs/get-started/, then in this folder run:

```bash
quarto preview
```
