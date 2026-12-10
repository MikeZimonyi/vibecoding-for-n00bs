# Publishing this course

The simplest home for this project is a public GitHub repository. The Markdown files are readable directly on GitHub, and the same repository can also be published as a small website using GitHub Pages.

## Option 1: Publish as a GitHub repository

1. Sign in to GitHub and create a new repository.
2. Give it a clear name, such as `vibe-coding-for-non-programmers`.
3. Set visibility to **Public** if you want anyone to read and contribute.
4. Do not initialise the repository with another README, licence or `.gitignore`; this folder already contains them.
5. Upload the **contents** of this folder to the repository root. Do not upload only the ZIP file.
6. Check that the root `README.md`, `LICENSE`, `CONTRIBUTING.md` and `docs/` folder appear in the repository.
7. Enable Issues and Discussions if you want community questions and proposals. Review the repository's moderation and notification settings.

Suggested repository description:

> A beginner-friendly course on vibe coding: using AI tools safely, understanding app architecture, managing permissions and costs, and overseeing AI-generated software.

Suggested topics: `vibe-coding`, `ai-assisted-development`, `non-programmers`, `software-architecture`, `coding-agents`, `application-security`, `technical-literacy`, `beginner-friendly`.

## Option 2: Publish a website with GitHub Pages

This repository includes a basic Jekyll configuration and a `docs/` folder prepared for GitHub Pages.

1. First publish the repository as described above.
2. Open **Settings → Pages** in the repository.
3. Under the build and deployment settings, choose **Deploy from a branch**.
4. Select the default branch (usually `main`) and the `/docs` folder, then save.
5. GitHub will show the website address when the Pages deployment is ready.
6. Open the published site and check the navigation, links and mobile layout.

GitHub's Pages settings and interface can change. Follow the current [GitHub Pages documentation](https://docs.github.com/pages) if the labels differ.

## Before inviting contributions

- Add a maintainer contact method to the repository profile or organisation page so people can report conduct or security concerns privately.
- Decide who will review pull requests and how often the resource list will be checked.
- Consider enabling private vulnerability reporting in the repository's Security settings.
- Confirm that CC BY 4.0 is the licence you want for the original educational content.
- Add a short note describing the project's scope and what kinds of contributions are welcome.
- Set a review cadence for AI product documentation, because permissions, account integrations and pricing can change quickly.

## Other hosting options

- **GitLab or Codeberg:** Host the Markdown repository and accept contributions using merge requests or pull requests. Check whether the platform supports the website build you want.
- **A documentation site:** Tools such as MkDocs or Docusaurus can turn the Markdown into a more structured website, but add maintenance and build configuration.
- **A wiki or community platform:** Useful for discussion, but keep a version-controlled source repository as the canonical place for edits and history.

For a first release, a public GitHub repository plus GitHub Pages is a good balance of discoverability, version history and contribution workflow.
