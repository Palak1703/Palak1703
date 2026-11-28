# Install your animated GitHub profile

## 1. Create the special profile repository
Create a **public** repository named exactly `Palak1703` (matching your GitHub username).

## 2. Upload these files
Upload `README.md`, the `assets/` folder, and `.github/workflows/snake.yml` to the root of that repository.
If the repository already exists, download/backup its current README before replacing it.

## 3. Enable GitHub Actions
Open the repository's **Settings → Actions → General**.
Under Workflow permissions, allow the workflow to read and write repository contents.
Save the setting.

## 4. Run the snake workflow
Open **Actions → Generate contribution snake → Run workflow**.
After it completes, GitHub creates/updates an `output` branch containing the animated SVG.
The README already references that file.

## 5. Check the profile
Open https://github.com/Palak1703 and refresh after the workflow finishes.

## Notes
- The hero is a GIF stored in this repository, so it does not depend on a third-party image host.
- The typing animation and stats cards use external services. If one is unavailable, the rest of the README still works.
- GitHub sanitizes README HTML and does not allow arbitrary JavaScript or custom CSS. Use GIF/SVG image assets for animation.
- The snake only shows contribution activity GitHub makes available. It does not create contributions or increase your activity.
- Review every listed technology and project description before publishing. Remove anything you have not actually used or that no longer matches the repository.
