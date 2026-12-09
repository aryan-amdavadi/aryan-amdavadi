# Aryan Amdavadi — profile kit

## Install

1. Open https://github.com/aryan-amdavadi/aryan-amdavadi. Save a copy of the existing README before replacing it.
2. Copy `README.md` and the entire `assets/` directory to the root of the default branch. Commit both together. Do not copy `INSTALL.md` unless you want it in the repository.
3. Open the profile and check both light and dark themes. The hero and footer use local SVG artwork; the hero respects reduced-motion preferences where supported. The other live cards rely on third-party services and may occasionally be unavailable or cached. The portfolio and social links were taken from the repository metadata or existing profile; check their destinations before publishing.

## Optional: animated contribution snake

1. Copy `.github/workflows/contribution-snake.yml` into the same path in the repository. (On macOS, Command+Shift+. toggles hidden files in Finder.)
2. In the repository's Actions tab, select **Contribution snake**, then **Run workflow**. If Actions or write access is restricted by repository settings, enable the necessary permissions only if you are comfortable doing so.
3. Confirm the workflow succeeded and the `output` branch contains `snake.svg` and `snake-dark.svg`. Remove the opening `<!-- OPTIONAL CONTRIBUTION SNAKE: ...` line and its closing `-->` line from the README to show the animation.
4. The workflow runs daily and writes only the generated assets to the `output` branch. Use a different branch name in both the workflow and README if you already use `output` for other content. The action references use major version tags; for stricter supply-chain security, review and pin both actions to verified full commit SHAs before enabling.

The workflow is optional; the README works without it. The workflow has not been run against your repository. No changes have been pushed to GitHub.

## Maintenance

- Keep featured project descriptions synchronized with the public source repositories.
- Remove any external card that no longer loads. For GitHub Readme Stats, upstream recommends self-hosting or generated SVGs for improved availability: https://github.com/anuraghazra/github-readme-stats.
- The visitor count counts loads according to its provider, not necessarily unique people. Language composition is not a measure of proficiency.
- GitHub Markdown supports images, HTML tables, picture sources, collapsible details and Mermaid. Arbitrary scripts or custom page CSS are not supported.
