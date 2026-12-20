# CPU Lab — Computer Architecture Project

CPU Lab is a responsive, browser-based educational dashboard for exploring core computer architecture concepts.

## Modules
- **ALU Simulator:** 8-bit arithmetic and bitwise operations (ADD, SUB, AND, OR, XOR, NOT).
- **Register Bank:** inspect and edit eight 8-bit general-purpose registers.
- **Instruction Cycle:** step through Fetch, Decode and Execute.
- **CPU Pipeline:** visualize a simplified five-stage instruction pipeline.
- **Number Systems:** convert non-negative values between binary, decimal and hexadecimal.

## Run locally
No build tools or package installation are required. Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Create a GitHub repository named `CPU-Lab`.
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for GitHub Pages to publish. The site URL will appear in the Pages section.

## Academic note
This is an educational demonstration. The pipeline view is a simplified conceptual model and does not model hazards, forwarding, cache behavior, or a specific commercial CPU.
