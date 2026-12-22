# PostYear


<img width="1875" height="843" alt="Screenshot 2026-12-22 132516" src="https://github.com/user-attachments/assets/9bc5caa5-62f1-4e06-b302-6cf06a0e071c" />

<img width="1908" height="877" alt="Screenshot 2026-12-22 140440" src="https://github.com/user-attachments/assets/66a9cea1-88ee-4937-aef7-5e1b7db12ad2" />

<img width="1906" height="860" alt="Screenshot 2026-12-22 140459" src="https://github.com/user-attachments/assets/b0de694b-c5c8-402f-9a89-ae72d5ffeda3" /> 

<img width="1114" height="816" alt="Screenshot 2026-12-22 140554" src="https://github.com/user-attachments/assets/c3ec8f6a-48ad-4a31-b7a4-336bb5e11038" />
<img width="1844" height="913" alt="Screenshot 2026-12-22 140542" src="https://github.com/user-attachments/assets/152cee23-e6bc-4081-b576-c54034b62a1d" />
<img width="1908" height="832" alt="Screenshot 2026-12-22 140523" src="https://github.com/user-attachments/assets/ef213bc0-a9d5-47af-a9a3-bcb89608cce3" />
<img width="1880" height="865" alt="Screenshot 2026-12-22 140512" src="https://github.com/user-attachments/assets/633e4e62-52c3-49b1-aebb-55be9aa00710" />











LinkedIn analytics export to collectible cards. Static files, no build step, no server.

## Run

    python3 -m http.server 8000     # open http://localhost:8000

## Deploy

Upload this folder to Vercel, Netlify or GitHub Pages. No settings needed.


## Built with

HTML, CSS, JavaScript, Canvas 2D (animated, tappable cards), ZIP and CSV export, SheetJS (CDN), Google Fonts, MediaRecorder (video), Web Share, Clipboard,

Web Audio, a small built-in PDF writer, service worker + manifest (installable).

AI captions use Claude only when the page is opened as a Claude artifact; elsewhere a built-in template writer runs.


# PostYear Your LinkedIn Year, Wrapped

**Turn your LinkedIn activity into a year worth remembering.**

PostYear is an open-source, Spotify Wrapped-inspired web application that transforms a user's LinkedIn year into a personalized visual recap. It presents professional activity and career highlights in an engaging, story-based format.

The project is designed to make professional reflection more interactive, accessible, and shareable. Anyone can explore the source code, fork the repository, customize the experience, suggest improvements, and contribute to the project.

**Live Demo:** https://postyear-wrapped.vercel.app/  
**Source Code:** https://github.com/Ragunathapoorva/postyear-wrapped

---

## Table of Contents

- [Project Overview](#project-overview)
- [Why PostYear?](#why-postyear)
- [Key Features](#key-features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Dependencies](#dependencies)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Deployment](#deployment)
- [Open-Source Contributions](#open-source-contributions)
- [Forking and Customization](#forking-and-customization)
- [Commit Guidelines](#commit-guidelines)
- [License](#license)
- [Author](#author)

---

## Project Overview

PostYear is a lightweight, browser-based application inspired by the storytelling format of Spotify Wrapped.

Spotify Wrapped turns listening history into a personalized annual experience. PostYear applies a similar concept to professional activity on LinkedIn.

The idea is simple: instead of looking at professional activity as disconnected posts, interactions, and achievements, present the year as a visual story.

The application provides a foundation for creating a personalized professional recap through a sequence of interactive screens. The experience focuses on visual storytelling, responsive layouts, and a straightforward browser-based implementation.

### Project Goals

- Make professional year-end reflection more engaging.
- Present LinkedIn-related activity in a visual storytelling format.
- Create a responsive experience for desktop and mobile users.
- Keep the application lightweight and accessible.
- Make the source code easy to understand, modify, and extend.
- Encourage developers to collaborate through open-source contributions.

### Who Is This Project For?

- Developers interested in frontend development.
- Students exploring JavaScript and browser technologies.
- Designers interested in interactive storytelling.
- Open-source contributors looking for a project to improve.
- Anyone interested in creating personalized professional experiences.

---


## Why PostYear?

Professional growth is more than a job title or a list of achievements. It includes learning, building projects, sharing knowledge, connecting with people, and exploring new opportunities.

PostYear explores a more engaging way to represent that journey.

The project combines:

1. **Data presentation:** Organizing professional information into meaningful sections.
2. **Visual storytelling:** Presenting information through a sequence of designed screens.
3. **Interaction:** Making the experience more engaging than a traditional static report.
4. **Accessibility:** Keeping the application available through a standard web browser.
5. **Community:** Allowing developers to extend and improve the project.

---

## Key Features

### 1. Wrapped-Style Experience

A sequence of visual screens presents a year-in-review experience inspired by modern music and social media recaps.

### 2. Responsive Design

The interface is designed to work across desktop, tablet, and mobile screen sizes.

### 3. Lightweight Frontend

The application uses standard web technologies without requiring a large frontend framework.

### 4. Progressive Web App Foundation

The project includes a web app manifest and service worker to support browser installation capabilities and caching functionality.

### 5. Shareable Experience

The project is designed around a visual format that can be adapted for sharing professional highlights.

### 6. Customizable Source Code

Developers can modify the design, content, animations, layouts, and application behavior.

---

## How It Works

The application is organized around a browser-based frontend.

**General application flow:**

1. The browser loads the main HTML document.
2. CSS styles define the layout, visual appearance, and responsive behavior.
3. JavaScript controls the interactive experience and application logic.
4. The browser renders the experience using its native web capabilities.
5. The web manifest provides application metadata.
6. The service worker supports the configured caching and offline-related behavior.

The current implementation should be understood as a frontend experience. Do not assume that it connects directly to LinkedIn or retrieves private LinkedIn account data automatically.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure and content |
| CSS3 | Styling, layouts, animations, and responsive design |
| JavaScript | Application logic and user interactions |
| Web App Manifest | Progressive Web App metadata |
| Service Worker API | Browser caching and offline capabilities |
| Vercel | Hosting and deployment |

### Why These Technologies?

**HTML5**

Provides the semantic structure of the application and organizes the content displayed in the browser.

**CSS3**

Handles visual presentation, responsive layouts, transitions, and animations without requiring an additional styling framework.

**JavaScript**

Controls the interactive experience, updates interface elements, and handles browser-side application behavior.

**Web App Manifest**

Defines application metadata such as the application name, icons, display mode, and theme information.

**Service Worker**

Runs separately from the main browser page and can intercept network requests to implement caching and offline functionality.

**Vercel**

Provides a hosting platform for deploying the static web application and making it accessible through a public URL.

---

## Dependencies

PostYear is intentionally built using native browser technologies.

### Runtime Dependencies

The application does not require a Node.js runtime or a backend server for its basic static frontend experience.

| Dependency | Requirement | Purpose |
|---|---|---|
| Modern web browser | Required | Runs the application |
| HTML5 | Required | Renders application structure |
| CSS3 | Required | Displays application styles |
| JavaScript | Required | Runs application logic |
| Service Worker API | Browser support required | Enables configured caching functionality |
| Web App Manifest | Browser support required | Provides installable application metadata |

### Development Requirements

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code hosting and collaboration |
| Visual Studio Code | Recommended code editor |
| Python or another local HTTP server | Serves the application during development |
| Vercel | Optional deployment platform |

### External Packages

The current project structure does not indicate a required npm package installation.

There is no need to run `npm install` unless additional package-based functionality is introduced.

This keeps the initial project setup simple and reduces unnecessary dependencies.

---

## Project Structure

  
``` text
postyear-wrapped/
│
├── index.html
│   └── Main application entry point
│
├── icon.svg
│   └── Application icon
│
├── manifest.webmanifest
│   └── Progressive Web App configuration
│
├── sw.js
│   └── Service worker and caching logic
│
├── vercel.json
│   └── Vercel deployment configuration
│
├── README.md
│   └── Project documentation
│
└── LICENSE
    └── Open-source license
    
```

### Important Files

**index.html**

The main entry point of the application. It contains the HTML structure and references the stylesheets and JavaScript used by the application.

**icon.svg**

Contains the scalable vector icon used by the application.

**manifest.webmanifest**

Defines the metadata required for the Progressive Web App experience.

**sw.js**

Contains the service worker implementation. Its actual caching and offline behavior depends on the logic configured in this file.

**vercel.json**

Contains deployment-related configuration for Vercel.

**LICENSE**

Defines the permissions and conditions under which other developers can use, modify, and distribute the project.

---

## Getting Started

Follow these steps to run PostYear locally.

### Prerequisites

- Git installed on your computer.
- Python installed, or another local HTTP server.
- A modern web browser.
- A code editor such as Visual Studio Code.

### 1. Clone the Repository

```bash
git clone https://github.com/Ragunathapoorva/postyear-wrapped.git
```

### 2. Navigate to the Project

```bash
cd postyear-wrapped
```

### 3. Start a Local Development Server

Using Python:

```bash
python -m http.server 8000
```

Alternatively, use:

```bash
py -m http.server 8000
```

### 4. Open the Application

Visit the following URL in your browser:

```text
http://localhost:8000
```

The application should now be available locally.

**Note:** A local HTTP server is recommended because service workers generally require a secure context. Browsers treat localhost as a secure context for development.

---

## Deployment

PostYear can be deployed as a static website using platforms such as Vercel.

### Deploy with Vercel

1. Push your project to a GitHub repository.
2. Sign in to Vercel.
3. Select **Add New Project**.
4. Import your GitHub repository.
5. Configure the project as a static frontend.
6. Deploy the project.

No backend deployment or build command is required for the basic static implementation.

If you introduce a build tool or framework later, update the deployment configuration accordingly.

---

## Open-Source Contributions

PostYear is open source and welcomes contributions from developers, designers, students, and the wider community.

You are welcome to:

- Fork the repository.
- Improve the user interface.
- Fix bugs and improve performance.
- Improve mobile responsiveness.
- Add new features and interactions.
- Improve accessibility.
- Update documentation.
- Suggest new ideas through GitHub Issues.

Every meaningful contribution helps improve the project.

### Contribution Workflow

#### Step 1: Fork the Repository

Open the original repository:

https://github.com/Ragunathapoorva/postyear-wrapped

Click the **Fork** button to create your own copy under your GitHub account.

#### Step 2: Clone Your Fork

Replace `YOUR_USERNAME` with your GitHub username.

```bash
git clone https://github.com/YOUR_USERNAME/postyear-wrapped.git
```

#### Step 3: Navigate to the Project

```bash
cd postyear-wrapped
```

#### Step 4: Create a New Branch

Create a separate branch for your contribution.

```bash
git checkout -b feature/your-feature-name
```

For bug fixes:

```bash
git checkout -b fix/bug-description
```

#### Step 5: Make Your Changes

Modify the code, fix issues, or introduce improvements.

Before submitting, test your changes locally and make sure existing functionality is not broken.

#### Step 6: Stage Your Changes

```bash
git add .
```

#### Step 7: Commit Your Changes

Use a meaningful commit message.

```bash
git commit -m "feat: improve responsive layout"
```

Other examples:

```bash
git commit -m "fix: resolve mobile navigation issue"
git commit -m "docs: improve project documentation"
git commit -m "style: refine application interface"
```

#### Step 8: Push Your Branch

```bash
git push origin feature/your-feature-name
```

#### Step 9: Create a Pull Request

1. Open your fork on GitHub.
2. Select **Compare & pull request**.
3. Set the original PostYear repository as the base repository.
4. Select the branch containing your changes.
5. Explain what you changed and why.
6. Submit your Pull Request for review.

Once reviewed, your contribution may be merged into the original project.

### Contribution Guidelines

- Keep changes focused and easy to review.
- Follow the existing project structure.
- Write readable and maintainable code.
- Avoid introducing unnecessary dependencies.
- Test changes before submitting a Pull Request.
- Provide clear commit messages.
- Explain important changes in your Pull Request.
- Do not submit unrelated changes in the same Pull Request.

---

## Forking and Customization

You are free to fork PostYear and build your own version.

Possible customization ideas include:

- Creating a different year-in-review experience.
- Introducing new visual themes.
- Adding more interactive transitions.
- Improving the presentation of professional statistics.
- Supporting additional screen sizes.
- Building new browser-based storytelling experiences.

If you publish a modified version, retain the original copyright and license notices as required by the MIT License.

---

## Commit Guidelines

For consistent project history, use descriptive commit messages.

| Prefix | Usage | Example |
|---|---|---|
| `feat:` | New functionality | `feat: add new recap screen` |
| `fix:` | Bug fixes | `fix: correct mobile layout` |
| `docs:` | Documentation | `docs: update README` |
| `style:` | Styling changes | `style: improve typography` |
| `refactor:` | Code improvements | `refactor: simplify navigation logic` |
| `perf:` | Performance improvements | `perf: optimize asset loading` |
| `test:` | Tests | `test: add interaction checks` |

---

## License

This project is licensed under the **MIT License**.

The MIT License is a permissive open-source license that allows developers to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software.

### What Does This Mean?

You can:

- Use the project for personal purposes.
- Use the project for commercial purposes.
- Modify the source code.
- Fork the repository.
- Distribute your own version.
- Include the project in other software.
- Create derivative projects.

### What Must You Do?

You must include the original copyright notice and the MIT License text in copies or substantial portions of the software.

### What Does the License Not Guarantee?

The software is provided "as is", without warranty of any kind. The original author is not liable for claims or damages arising from its use.

### MIT License

Add a file named `LICENSE` in the root directory of the repository and include the standard MIT License text with the correct copyright holder and year.

For the official license text, visit:

https://opensource.org/license/mit

---

## Author

**Ragunath S**

Aspiring Software Developer | Full Stack Developer | AI/ML Enthusiast

- GitHub: https://github.com/Ragunathapoorva
- LinkedIn: https://www.linkedin.com/in/ragunath-suresh-8b586b268/

---

## Support and Feedback

If you find a bug, have an improvement idea, or want to contribute, open a GitHub Issue or submit a Pull Request.

Contributions, feedback, and suggestions from the open-source community are welcome.

**Built to make professional year-in-review experiences more engaging and accessible.**

If you find PostYear useful, consider giving the repository a Star on GitHub.


 
<div align="center">

# PostYear

### Your LinkedIn Year. Your Story. Your Wrapped.

**Turn your LinkedIn professional activity into a beautiful, animated year-in-review experience.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20PostYear-7C3AED?style=for-the-badge)](https://postyear-wrapped.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github)](https://github.com/Ragunathapoorva/postyear-wrapped)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=22&pause=1000&color=8B5CF6&center=true&vCenter=true&width=600&lines=Your+year%2C+visualized.;Your+professional+journey%2C+celebrated.;No+login.+No+signup.+Just+your+story." alt="PostYear animated tagline" />

</div>

---

## About PostYear

PostYear is an open-source, Spotify Wrapped-inspired web application that transforms your LinkedIn analytics into a personalized, interactive year-in-review.

Instead of looking at numbers in a spreadsheet, discover your professional journey through animated cards, achievements, statistics, and shareable visuals.

Whether you're a student, developer, creator, or working professional, PostYear helps you look back at your year and celebrate your progress.

**No account required. No signup. No LinkedIn authentication. Just open the website and start.**

## Live Experience

<div align="center">

**[LAUNCH POSTYEAR](https://postyear-wrapped.vercel.app/)**

Explore the experience directly in your browser.

</div>

## Screenshots

<div align="center">

<img src="https://github.com/user-attachments/assets/9bc5caa5-62f1-4e06-b302-6cf06a0e071c" width="85%" alt="PostYear preview 1"/>

<img src="https://github.com/user-attachments/assets/66a9cea1-88ee-4937-aef7-5e1b7db12ad2" width="85%" alt="PostYear preview 2"/>

<img src="https://github.com/user-attachments/assets/b0de694b-c5c8-402f-9a89-ae72d5ffeda3" width="85%" alt="PostYear preview 3"/>

<img src="https://github.com/user-attachments/assets/c3ec8f6a-48ad-4a31-b7a4-336bb5e11038" width="85%" alt="PostYear preview 4"/>

<img src="https://github.com/user-attachments/assets/152cee23-e6bc-4081-b576-c54034b62a1d" width="85%" alt="PostYear preview 5"/>

<img src="https://github.com/user-attachments/assets/ef213bc0-a9d5-47af-a9a3-bcb89608cce3" width="85%" alt="PostYear preview 6"/>

<img src="https://github.com/user-attachments/assets/633e4e62-52c3-49b1-aebb-55be9aa00710" width="85%" alt="PostYear preview 7"/>

</div>

---

## Features

### 1. Your Professional Year, Wrapped

- Interactive, animated storytelling experience.
- Visualize your LinkedIn activity through individual cards.
- Discover professional highlights and achievements.
- Explore your year through a gallery of generated cards.

### 2. LinkedIn Analytics Import

- Upload your LinkedIn analytics `.xlsx` export.
- Drag and drop your analytics file.
- Process spreadsheet data directly in the browser.
- Explore your activity without manually entering every statistic.

### 3. Demo Mode

Don't have your LinkedIn analytics file?

Use sample data to explore PostYear and experience the features before uploading your own information.

### 4. Achievement Cards

- Unlockable achievement badges.
- Personalized professional highlights.
- Animated Canvas-based visual cards.
- Multiple visual themes and styles.

### 5. Personalization

Customize your experience with:

- Your name.
- Professional headline or role.
- Profile picture.
- Different visual themes.
- Profile photo visibility controls.

### 6. Export and Share

Take your professional story beyond the website.

| Export | Description |
|---|---|
| PNG | Save individual cards as images |
| ZIP | Download all generated cards |
| CSV | Export daily analytics data |
| Poster | Create a shareable poster |
| PDF | Export a multi-page carousel |
| Video | Record your animated experience as MP4 when supported, otherwise WebM |

### 7. Caption Generator

Create LinkedIn-ready captions with different writing styles:

- Proud
- Humble
- Funny
- Bold

Generate a caption to accompany your year-in-review post.

### 8. Posting Coach

Get suggestions to help present your professional highlights and share your achievements.

### 9. Challenge and Compare

- Generate a shareable challenge link or code.
- Invite another person to compare selected professional statistics.
- Make professional year-end reflections more interactive.

### 10. Mobile-Friendly Experience

- Responsive interface.
- Touch-friendly interactions.
- Animated cards.
- Browser-based sharing capabilities.

---

## How It Works

```mermaid
flowchart TD
    A["Open PostYear"] --> B["Choose Your Experience"]
    B --> C{"Have LinkedIn Analytics?"}
    C -->|Yes| D["Upload XLSX File"]
    C -->|No| E["Explore Demo Mode"]
    D --> F["Browser Processes Data"]
    E --> F
    F --> G["Generate Animated Cards"]
    G --> H["Explore Achievements"]
    H --> I["Personalize Your Recap"]
    I --> J["Export Your Year"]
    J --> K["Share Your Story"]
```

### Getting Started as a User

1. Open [PostYear](https://postyear-wrapped.vercel.app/).
2. No sign-in or registration is required.
3. Choose demo mode or upload your LinkedIn analytics Excel file.
4. Explore your animated cards and achievements.
5. Customize your profile and visual theme.
6. Export your cards, poster, PDF, or video.
7. Share your professional year with your network.

**Important:** PostYear does not automatically access LinkedIn accounts. Users must provide their own exported analytics file to generate a personalized recap.

---

## Privacy

PostYear is designed as a browser-based experience.

- No account registration is required.
- No LinkedIn password is requested.
- No LinkedIn OAuth authentication is required.
- Uploaded spreadsheet processing happens in the browser.
- The project does not require a backend upload service for its core functionality.

External resources such as Google Fonts and the SheetJS CDN may be requested by the browser.

Always use your own exported analytics file and avoid sharing sensitive information publicly.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling, responsive layouts and animations |
| JavaScript | Application logic and interactions |
| Canvas 2D | Animated cards and visual rendering |
| SheetJS | Excel spreadsheet processing |
| MediaRecorder API | Video recording |
| Web Share API | Sharing supported content |
| Clipboard API | Copying generated content |
| Web Audio API | Audio interactions |
| ZIP / CSV utilities | Data and card exports |
| Built-in PDF writer | PDF generation |
| Web App Manifest | Installable application metadata |
| Service Worker | Browser caching |
| Vercel | Hosting and deployment |

The application uses native browser technologies and does not require a frontend framework or backend server for its core functionality.

---

## Project Structure

```text
postyear-wrapped/
│
├── index.html
│   └── Main application, styles and JavaScript
│
├── icon.svg
│   └── Application icon
│
├── manifest.webmanifest
│   └── Progressive Web App configuration
│
├── sw.js
│   └── Service worker and caching logic
│
├── vercel.json
│   └── Deployment configuration
│
├── LICENSE
│   └── MIT License
│
└── README.md
    └── Project documentation
```

---

## Run Locally

You can run PostYear on your computer without installing Node.js packages.

### Prerequisites

- Git
- Python 3
- A modern web browser
- Visual Studio Code (recommended)

### 1. Clone the repository

```bash
git clone https://github.com/Ragunathapoorva/postyear-wrapped.git
```

### 2. Navigate to the project

```bash
cd postyear-wrapped
```

### 3. Start a local server

**Windows:**

```powershell
py -m http.server 8000
```

**macOS / Linux:**

```bash
python3 -m http.server 8000
```

### 4. Open in your browser

```text
http://localhost:8000
```

That's it. PostYear is running locally.

No `npm install`, build command, or backend setup is required for the current static application.

---

## Deployment

PostYear can be deployed using any static website hosting platform.

### Deploy with Vercel

1. Fork or clone this repository.
2. Push your code to GitHub.
3. Open [Vercel](https://vercel.com/).
4. Import your GitHub repository.
5. Configure it as a static website.
6. Deploy.

No build command or output directory is required for the current static implementation.

You can also deploy using Netlify or GitHub Pages.

---

## Browser Compatibility

PostYear uses modern browser APIs.

| Feature | Browser requirement |
|---|---|
| Main application | Modern JavaScript-enabled browser |
| Excel import | Browser with File API support |
| Animated cards | Canvas 2D support |
| Video export | MediaRecorder support |
| Native sharing | Web Share API support |
| PWA installation | Browser with manifest support |

Some export features depend on browser and device support. For example, MP4 recording is not available in every browser, so WebM may be used instead.

---

## Roadmap

Ideas for future improvements:

- [ ] More professional year-in-review themes.
- [ ] Additional achievement categories.
- [ ] More detailed analytics visualizations.
- [ ] Improved accessibility.
- [ ] More customization options.
- [ ] Additional export formats.
- [ ] Improved mobile storytelling experience.
- [ ] More social sharing templates.
- [ ] Additional comparison and challenge options.

Suggestions and contributions are welcome.

---

## Contributing

PostYear is an open-source project. Contributions from developers, designers, students, and creators are welcome.

### How to contribute

1. Fork this repository.
2. Clone your fork.
3. Create a new branch.
4. Make your changes.
5. Test your changes locally.
6. Commit and push your work.
7. Open a Pull Request.

Example:

```bash
git checkout -b feature/new-feature

git add .

git commit -m "feat: add new feature"

git push origin feature/new-feature
```

Please keep contributions focused, readable, and consistent with the existing project.

---

## License

This project is licensed under the **MIT License**.

You are free to use, modify, distribute, and build upon this project in accordance with the license terms.

See the [LICENSE](LICENSE) file for details.

---

## Author

<div align="center">

### Ragunath S

Aspiring Software Developer | Full Stack Developer | AI/ML Enthusiast

[GitHub](https://github.com/Ragunathapoorva) · [LinkedIn](https://www.linkedin.com/in/ragunath-suresh-8b586b268/)

</div>

---

<div align="center">

**Your year is more than numbers. It's your journey.**

Made with care by Ragunath S.

If you like PostYear, consider giving this repository a star.

[Explore PostYear](https://postyear-wrapped.vercel.app/) · [View Source Code](https://github.com/Ragunathapoorva/postyear-wrapped)

</div>



