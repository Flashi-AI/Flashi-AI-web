<div align="center">

<!-- Logo Placeholder -->
<img src="assets/flashi-logo.svg" alt="Flashi AI Logo" width="120" height="120">

# Flashi AI

### Turn resources into flashcards & quizzes

[![Version](https://img.shields.io/badge/version-v0.1.0--alpha-blue.svg)](https://github.com/flashi-ai/flashi-web)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Web-orange.svg)](https://github.com/flashi-ai/flashi-web)

</div>

---

## 🎯 About Flashi AI

**Flashi AI** is an AI-powered learning and study platform designed specifically for university students. It transforms learning resources into structured flashcards and university-level quizzes automatically, helping students study smarter, faster, and more effectively.

Upload or paste your PDFs, lecture notes, text content, or links — and Flashi AI processes them into:

- **Structured flashcards** for active recall
- **Quiz questions** aligned with university standards
- **A study-first workflow** focused on retention and understanding

This repository (`flashi-web`) contains the **Web Application** for Flashi AI.

---

## ✨ Features

- 📄 **Resource-to-Flashcard Generation** — Convert PDFs, notes, and text into study cards
- 📝 **Resource-to-Quiz Generation** — Generate academic-level quiz questions automatically
- 🖥️ **Web-Based Interface** — Clean, distraction-free study experience
- 🎓 **University-Level Content** — Designed for academic rigor, not casual quizzes
- 🔗 **API Integration** — Connects to Flashi AI backend services

---

## 🏗️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **Next.js / React** | Frontend framework |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Styling and design system |
| **REST / GraphQL** | API communication (TBD) |
| **State Management** | TBD |

---

## 📦 Project Structure

```
flashi-web/
├── public/                # Static assets
│   └── assets/           # Logos, images, icons
├── src/
│   ├── components/       # Reusable UI components
│   ├── pages/            # Next.js pages
│   ├── services/         # API integration layer
│   ├── styles/           # Global styles
│   └── utils/            # Helper functions
├── .env.example          # Environment variable template
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/flashi-ai/flashi-web.git
   cd flashi-web
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Edit `.env.local` with your configuration:
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:5000
   NEXT_PUBLIC_AI_SERVICE_URL=http://localhost:8000
   ```

4. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

---

## 🌍 Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `NEXT_PUBLIC_API_URL` | Flashi API backend endpoint | `http://localhost:5000` |
| `NEXT_PUBLIC_AI_SERVICE_URL` | AI processing service URL | `http://localhost:8000` |

---

## 🎯 Target Audience

- University and college students
- Self-learners preparing for exams
- Students using active recall and spaced repetition techniques

---

## 🛣️ Roadmap

### Current (v0.1.0-alpha)

- ✅ Basic UI/UX structure
- ✅ Resource upload interface
- 🚧 Flashcard generation workflow
- 🚧 Quiz generation workflow

### Upcoming

- 🔐 User authentication
- 📊 Study dashboard and progress tracking
- 📱 Mobile app integration (iOS & Android)
- 🧠 Spaced repetition algorithm
- 🌙 Dark mode support
- 🔗 Third-party integrations (Notion, Google Drive)

---

## 🤝 Contributing

We welcome contributions! Whether it's bug reports, feature requests, or pull requests — your input helps make Flashi AI better.

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

For detailed guidelines, see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 🏢 Organization

This project is part of the **Flashi AI** ecosystem:

| Repository | Platform |
|------------|----------|
| [flashi-web](https://github.com/flashi-ai/flashi-web) | Web Application |
| [flashi-ios](https://github.com/flashi-ai/flashi-ios) | iOS Application |
| [flashi-android](https://github.com/flashi-ai/flashi-android) | Android Application |
| [flashi-api](https://github.com/flashi-ai/flashi-api) | Backend API |
| [flashi-ai](https://github.com/flashi-ai/flashi-ai) | AI Processing Service |

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 📞 Contact & Support

- **Organization:** [Flashi AI](https://github.com/flashi-ai)
- **Issues:** [GitHub Issues](https://github.com/flashi-ai/flashi-web/issues)
- **Discussions:** [GitHub Discussions](https://github.com/flashi-ai/flashi-web/discussions)

---

<div align="center">

**Built with ❤️ for students, by developers**

[Website](https://flashi.ai) · [Documentation](https://docs.flashi.ai) · [Community](https://community.flashi.ai)

</div>
