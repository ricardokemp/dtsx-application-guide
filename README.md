# DTSX Application Guide

A responsive, browser-based preliminary assessment tool for industrial Distributed Temperature Sensing (DTS) applications using the Yokogawa DTSX product family.

## Features

- Responsive layout for desktop, laptop, tablet, and mobile screens.
- Four-step workflow covering application, process and installation, system requirements, and preliminary findings.
- Automated screening flags for cable temperature rating, thermal coupling, installation location, long optical routes, fiber-break requirements, redundancy, alarms, and system integration.
- Print-friendly assessment and TXT report download.
- Runs entirely in the browser. No backend, account, or external JavaScript dependency is required.

## Run locally

Open `index.html` in a modern browser. For local hosting, you can also run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub Pages

1. Open the repository settings.
2. Select **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

## Important technical disclaimer

This tool is intended for preliminary screening and information gathering only. Its automated findings are not a product recommendation, design approval, performance guarantee, cable qualification, hazardous-area assessment, or confirmation of application suitability. Confirm current product specifications, fiber and cable ratings, optical budgets, installation details, interfaces, and project requirements with the appropriate Yokogawa product and application engineering teams before making technical or commercial commitments.

The tool does not transmit entered project data to a server. All assessment logic runs locally in the user's browser.

## License

No license is granted unless one is added by the repository owner. Product names and trademarks remain the property of their respective owners.
