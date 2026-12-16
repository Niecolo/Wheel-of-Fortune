# Fortune Wheel

A customizable prize wheel for making quick, fun decisions. Add your own options, spin the wheel, and celebrate the result.

<img width="681" height="578" alt="{8A76C864-C771-4F56-ADDC-C19D419EA07D}" src="https://github.com/user-attachments/assets/f720bfda-59f2-4aa6-ab25-398a85ed83ba" />

## Features

- Edit the wheel by entering one choice per line (up to 100 choices).
- Choose a spin duration from 2 to 10 seconds.
- See the selected choice in a winner dialog with a confetti animation.
- Choices containing “Jackpot” are highlighted and share a 1% total chance when regular choices are also present. The remaining 99% is shared equally among regular choices.
- Responsive layout and accessible labels for key controls.
- Runs entirely in the browser; no dependencies, build tools, or server-side code required.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.

## Publish with GitHub Pages

1. Upload `index.html` and `README.md` to the root of a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the branch containing the app and the **/(root)** folder, then save.
5. Once deployment finishes, open the URL shown in the Pages settings.

## Customize

Replace the sample entries in the **Wheel choices** field with your own, putting each option on a separate line. Select **Update wheel** to apply the list. Adjust **Spin duration** to change how long each spin lasts.

If the list includes both Jackpot and non-Jackpot entries, the Jackpot entries share a 1% total chance. If every entry contains “Jackpot” (or none do), all entries have an equal chance.
