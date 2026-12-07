
# ZIVRA Platform Visual Prototype

The ZIVRA platform was developed as a proof of concept to investigate the standardised exchange and visualisation of movement data from different XR applications, and how this data can help therapists assess the quality of independently performed rehabilitation exercises.

This visual prototype is one of the outcomes of the ZIVRA research project (*Zelfstandig en Intensief trainen Via extended ReAlity*). It was created through an iterative human-centred design process involving therapists and rehabilitation patients, and demonstrates the platform's concepts, intended functionality and user interface. For more information about the ZIVRA research project, visit [Publinova](https://publinova.nl/project/zivra-zelfstandig-en-intensief-trainen-via-extended-reality-innovatie-in-cva-revalidatie).

The prototype includes interactive examples of:

- Monitoring patients and their progress, including identifying those who require additional attention.
- Viewing training sessions, including duration, activities and achieved goals.
- Visualising changes in Range of Motion (RoM), movement quality and training results over time.
- Exploring compensatory movements using a movement model, external camera footage and recordings of the VR environment.

The prototype uses fictional data and is intended for research and demonstration purposes only. It does not connect to live XR applications or process actual movement data and is not intended for clinical use.

### View the prototype
- Deployed clickable version on https://ictinnovaties-zorg.github.io/ZIVRA-visual-prototype/
- Video on youtube:

[![ZIVRA Platform Visual Prototype](https://img.youtube.com/vi/XA8a6SyhtuM/0.jpg)](https://www.youtube.com/watch?v=XA8a6SyhtuM)


## Project Partners

The consortium partners involved in this project are: [Adelante Zorggroep](https://www.adelantegroep.nl/), [HoloMoves](https://holomoves.nl/), [InMotion VR](https://corpusvr.com/), [Sint Maartenskliniek](https://www.maartenskliniek.nl/), [Vogellanden](https://www.vogellanden.nl/), [Windesheim University of Applied Sciences](https://www.windesheim.nl/onderzoek/lectoraten/ict-innovaties-in-de-zorg) and [Zuyd University of Applied Sciences](https://www.zuyd.nl/onderzoek/lectoraten/ondersteunende-technologie-in-de-zorg). 

Additional project partners include [Ergotherapie Nederland](https://ergotherapie.nl/), [Hersenletsel.nl](https://www.hersenletsel.nl/), the [Royal Dutch Society for Physical Therapy (KNGF)](https://www.kngf.nl/) and [Revalidatie Nederland](https://www.revalidatie.nl/).

The project is funded by [Regieorgaan SIA](https://www.sia-projecten.nl/project/zivra-zelfstandig-en-intensief-trainen-via-extended-reality-innovatie-in-cva-revalidatie) through the RAAK-Publiek funding programme.


# License

This project is licensed under the MIT License. You are free to use, copy, modify, merge, publish, distribute, sublicense and/or sell copies of the software, provided that the original copyright notice and license are included. See the [LICENSE](LICENSE.md) file for the full license text.

Third-party dependencies, libraries and assets included in or used by this project may be subject to separate license terms and conditions. Their respective licenses remain applicable and must be respected. An overview of third-party components and their associated licenses is provided in the [THIRD-PARTY-LICENSES](THIRD-PARTY-LICENSES.txt) file.
A Software Bill of Materials (SBOM) is provided to document the software components and dependencies used in this project. See the [SBOM](SBOM.json) file for details.

# Technologies

The prototype is built using:

- **React 19** – interactive user interface
- **TypeScript** – typed application development
- **Vinext and Vite** – application framework and build tooling
- **CSS** – styling and responsive layouts
- **Lucide React and Healthicons React** – icons
- **Node.js** – runtime and development environment

Additional tooling and infrastructure:

- **ESLint** – code linting
- **Node.js test runner** – automated testing
- **GitHub Actions** – automated deployment
- **GitHub Pages** – hosting
- **Cloudflare Workers and Wrangler** – local development environment
- **Drizzle ORM and Cloudflare D1** – database integration prepared for future use

# Code structure

| Directory | Description |
| --- | --- |
| `app/` | Contains the complete user interface, sample data, page structure and all dashboard styles. |
| `public/` | Contains files loaded directly by the browser, such as the favicon and the three demonstration videos. |
| `public/videos/` | Contains the camera footage, movement model and VR recording, which are played back synchronously. |
| `tests/` | Contains checks for the rendered page, session scores, daily totals and key interface requirements. |
| `worker/` | Contains the entry point for the server environment and handles image optimisation. |
| `db/` | Contains the database helper and Drizzle database schema; the current dashboard data is still defined directly in `app/page.tsx`. |
| `drizzle/` | Contains metadata for future database changes and migrations. |
| `examples/` | Contains a standalone D1 database example and is not part of the active dashboard page. |
| `build/` | Currently empty and contains no active application code. |

## Automatically Generated Directories

These directories normally do not need to be modified manually:

| Directory | Description |
| --- | --- |
| `node_modules/` | Installed npm packages; regenerated using `npm install`. |
| `dist/` | Production build output; regenerated using `npm run build`. |
| `.vinext/` | Temporary Vinext files generated during development and builds. |
| `.wrangler/` | Local state and temporary files for the Cloudflare development environment. |
| `.git/` | Local Git history and repository settings. |

## Key Files

| File | Description |
| --- | --- |
| `app/page.tsx` | Main dashboard file containing patient data, session data, charts, navigation and video synchronisation. |
| `app/globals.css` | All colours, fonts, dimensions, layouts, charts, tooltips and responsive styles. |
| `app/layout.tsx` | General HTML structure and metadata, including the page title and favicon. |
| `public/favicon.svg` | The purple ZIVRA favicon featuring the letter Z. |
| `public/videos/demo-2-camera.mp4` | Standard camera footage of the training session. |
| `public/videos/demo-2-model.mp4` | Animation of the measured movement model. |
| `public/videos/demo-2-vr.mp4` | Recording of the VR environment. |
| `tests/rendered-html.test.mjs` | Checks whether the dashboard renders correctly and whether scores, daily totals and chart data remain consistent. |
| `vite.config.ts` | Configures Vinext, the local development server and the production build. |
| `worker/index.ts` | Server entry point that forwards requests to the Vinext application. |
| `db/index.ts` | Creates a Drizzle connection when a D1 database is connected in the future. |
| `db/schema.ts` | Defines the database tables. |
| `drizzle.config.ts` | Configuration for generating database migrations. |
| `package.json` | Contains the scripts, project name and dependencies. |
| `package-lock.json` | Locks the exact dependency versions and is updated by npm. |
| `tsconfig.json` | TypeScript settings and the `@/` import path. |
| `next.config.ts` | Basic configuration for the Next/Vinext application. |
| `eslint.config.mjs` | Rules for static code analysis. |
| `postcss.config.mjs` | Processes CSS during development and builds. |
| `.gitignore` | Specifies which local and generated files should not be included in Git. |
| `.gitattributes` | Ensures consistent line endings for text files in Git. |

## Where to Make Changes

- Add or modify patients, sessions or chart values: `app/page.tsx`.
- Change colours, typography, dimensions or layout: `app/globals.css`.
- Replace the camera footage, movement model or VR video: `public/videos/` and, if necessary, the filenames in `MediaTriptych` in `app/page.tsx`.
- Change metadata or the favicon: `app/layout.tsx` and `public/favicon.svg`.
- Add a test or verify existing calculation rules: `tests/rendered-html.test.mjs`.
- Connect an actual database: `db/`, `drizzle.config.ts` and the bindings in `vite.config.ts`.

## Running Locally

Node.js 22.13 or later is required.

Using Windows PowerShell:

```powershell
npm.cmd install
npm.cmd run dev
```

Using another terminal:

```bash
npm install
npm run dev
```

Then open `http://localhost:3000`.

## Testing

Run the build and tests before delivering changes:

```powershell
npm.cmd run build
node --test tests/rendered-html.test.mjs
```

## Deploying with GitHub Pages

This project is built and deployed directly from `main` using GitHub Actions. In GitHub, select **GitHub Actions** as the deployment source, not **Deploy from a branch**.

### Initial Setup

1. Open the repository on GitHub.
2. Go to **Settings**, then **Pages**.
3. Under **Build and deployment**, select **GitHub Actions** as the **Source**.
4. Make sure the `main` branch contains the following files:
   - `.github/workflows/deploy-pages.yml` for building and deploying the application;
   - `next.config.ts` with the static export settings and the repository path `/ZIVRA-visual-prototype`.
5. Trigger the workflow for the first time by pushing to `main` or starting it manually via **Actions**.

For more information, see the official GitHub documentation on [configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) and [publishing with a custom workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).

### Publishing New Changes

1. Finish your work on the `main` branch and verify the project locally:

   ```powershell
   npm.cmd install
   npm.cmd run build
   node --test tests/rendered-html.test.mjs
   ```

2. Commit and push your changes to `main`:

   ```powershell
   git status
   git add .
   git commit -m "Describe the change here"
   git push origin main
   ```

3. Pushing to `main` automatically triggers the **Deploy ZIVRA to GitHub Pages** workflow. Open the **Actions** tab to monitor its progress. Deployment is complete once the workflow turns green.
4. Then open https://ictinnovaties-zorg.github.io/ZIVRA-visual-prototype/. It may take a short while after a successful workflow for the latest version to become visible.

### Manually Starting the Workflow

Open **Actions**, select **Deploy ZIVRA to GitHub Pages**, click **Run workflow**, select the `main` branch and confirm by clicking **Run workflow** again.

### Troubleshooting

- If a workflow fails (red status), check which step failed under **Actions** and open the corresponding error message.
- If `npm ci` reports an error involving `package-lock.json`, run `npm.cmd install` on `main` and commit the updated lock file as well.
- If the videos are missing online, check whether the files in `public/videos/` are tracked by Git.
- If the page is blank, unstyled or returns a 404, check that **Source** is still set to **GitHub Actions** and that the GitHub Pages settings in `next.config.ts` have been preserved.
- If the README appears instead of the application, **Source** is probably set to **Deploy from a branch**. Change this to **GitHub Actions** and run the workflow again.

# Acknowledgements

The development of this visual prototype was made possible through the contributions of [Luca Kessing](https://github.com/lckssng), Bachelor IT Student at Zuyd University of Applied Sciences.

We also thank all participating therapists, rehabilitation patients and project partners for their valuable input and feedback throughout the design and development process.

# Contributing

Contributions, suggestions and improvements are welcome. If you would like to contribute to this project, please open an issue to discuss proposed changes before submitting a pull request.

Please ensure that contributions:
- Are relevant to the purpose and scope of the ZIVRA platform.
- Include appropriate documentation where necessary.
- Do not introduce personal or identifiable patient data.
- Respect the licenses of third-party dependencies and assets.

By submitting a contribution, you agree that it may be distributed under the project's MIT License.

