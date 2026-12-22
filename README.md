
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



