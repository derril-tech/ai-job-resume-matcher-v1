# 🎯 AI Job Resume Matcher
**with OpenAI SDK**


🌐 **See the Live Application**: [https://ai-job-resume-matcher.vercel.app/](https://ai-job-resume-matcher.vercel.app/)

> **Land your next job with AI insight. Compare your resume with any job description and get actionable improvements instantly. Powered by advanced AI to help you stand out from the competition.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-15.1-black.svg)](https://nextjs.org/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)

---

## ✨ Features

### 🎯 **Core Functionality**
- 🤖 **AI-Powered Matching** - Advanced resume-to-job analysis with OpenAI GPT-4.1-mini
- 📊 **Match Score** - Get a precise compatibility score (0-100%)
- 💪 **Key Strengths** - Discover what makes your resume stand out
- 🎯 **Skill Gaps** - Identify missing skills and keywords
- 🔍 **Job Suggestions** - AI-powered job search with SerpAPI
- ✨ **Resume Optimizer** - AI rewrites your resume to match job descriptions

### 🎨 **Beautiful UI/UX**
- ✨ **Modern 2025 Design** - Glassmorphism, gradients, micro-animations
- 🌙 **Dark Mode** - Full theme support with smooth transitions
- 📱 **True Single-Page App** - No page reloads, just smooth state transitions
- 🎬 **Cinematic Background** - Hero video with elegant fallback
- 🎯 **Count-Up Animations** - Jaw-dropping score reveals
- ♿ **Accessible** - WCAG AA compliant with keyboard navigation

### 📊 **Dashboard Features**
- 📈 **Real-Time Analytics** - Total analyses, average scores, trending gaps
- 🔥 **Top Skill Gaps** - See what employers are looking for most
- 📊 **Anonymous Tracking** - Privacy-first, GDPR-compliant metrics
- ⚡ **Live Updates** - Dashboard refreshes with real data from Supabase

### 🚀 **Advanced Features**
- 💾 **Local History** - Persistent history in browser (localStorage)
- ⌨️ **Keyboard Shortcuts** - Power-user navigation (7 shortcuts)
- 🎨 **Progressive States** - Beautiful 5-step loading animation
- 🔗 **Share Results** - Generate shareable links with encoded results
- 📄 **PDF Export** - Download professional branded reports
- 🆚 **Comparison Mode** - Side-by-side analysis of two resumes
- 🔄 **Streaming AI** - Real-time token-by-token responses
- 💡 **AI Suggestions** - Click skill gaps for instant improvement ideas
- ✍️ **Resume Rewriter** - Complete resume optimization with before/after comparison

---

## 🏗️ Tech Stack

### **Backend** 🐍
- **FastAPI** - Modern Python web framework
- **OpenAI API** - GPT-4.1-mini for analysis & suggestions
- **Python 3.11+** - Latest features and performance
- **SerpAPI** - Real-time job search integration

### **Frontend** ⚛️
- **Next.js 15.1** - React 19 with App Router
- **Tailwind CSS** - Utility-first styling
- **shadcn/ui** - Beautiful component library
- **Lucide Icons** - Modern icon set
- **jsPDF** - Client-side PDF generation

### **Database & Cache** 💾
- **Supabase** - PostgreSQL with real-time capabilities (jobmatcher schema)
- **Upstash Redis** - Serverless job queue & caching (optional)

### **External APIs** 🔌
- **OpenAI** - GPT-4.1-mini for AI analysis
- **SerpAPI** - Job search and suggestions

### **Deployment** 🚀
- **Railway** - Backend API deployment
- **Vercel** - Frontend deployment
- **GitHub Actions Ready** - CI/CD pipeline

---


### 🏠 Homepage
*Beautiful landing page with glassmorphism design and cinematic video background*

### 🎮 Analysis Form
*Clean, intuitive interface for resume and job description input*

### 📊 Results View
*Comprehensive analysis with match score, strengths, gaps, and job suggestions*

### 📈 Dashboard
*Real-time analytics showing usage statistics and trending skill gaps*

### 🔄 Streaming View
*ChatGPT-style real-time AI response streaming*

### 🆚 Comparison Mode
*Side-by-side comparison of two analyses with diff highlighting*

---

## 📖 User Guide

### 🎯 Analyzing Your Resume

1. **Paste Job Description**
   - Copy the job posting you're interested in
   - Paste into the "Job Description" field

2. **Paste Your Resume**
   - Copy your current resume text
   - Paste into the "Resume" field
   - Supports plain text or formatted content

3. **Add Context (Optional)**
   - Job title: *"Senior Developer"*
   - Location: *"Remote"*

4. **Analyze**
   - Click **"Analyze Match"** or press `Cmd/Ctrl + Enter`
   - Watch the AI work its magic in real-time

5. **View Results**
   - **Match Score** - Your compatibility percentage
   - **Key Strengths** - What you're bringing to the table
   - **Skill Gaps** - Areas to improve or highlight
   - **Job Suggestions** - Similar roles you might like

### 💡 Using AI Suggestions

1. **Click Any Skill Gap**
   - Each gap badge is clickable
   - AI generates a professional bullet point
   - Example: "Kubernetes" → *"Deployed 15+ microservices..."*

2. **Copy or Regenerate**
   - Copy suggestion to clipboard
   - Get another suggestion if needed

### ✍️ Optimizing Your Resume

1. **Click "Optimize My Resume"**
   - Opens full-screen rewriter modal
   - AI rewrites entire resume to match job

2. **Review Changes**
   - **Before/After** comparison
   - **Desktop**: Side-by-side view
   - **Mobile**: Tabbed view

3. **See Improvements**
   - Keyword alignment metrics
   - List of enhancements made
   - Copy or download optimized version

### 📊 Using the Dashboard

1. **View Real-Time Stats**
   - Total analyses across all users
   - Average match score
   - Analyses today
   - Unique skill gaps tracked

2. **Top Skill Gaps**
   - See what employers want most
   - Trending technologies
   - Industry insights

### ⌨️ Keyboard Shortcuts

Press `Cmd/Ctrl + /` to see all shortcuts:

- `Cmd/Ctrl + Enter` - Submit analysis
- `Cmd/Ctrl + K` - Clear form
- `Escape` - Cancel/close
- `H` - Toggle history
- `F` - Focus form
- `R` - View results

### 🔗 Sharing Results

1. **Click "Share Results"**
   - Generates unique shareable link
   - Automatically copies to clipboard

2. **Send to Friends/Mentors**
   - Recipients see your full analysis
   - No sign-up required
   - Works instantly

### 💾 Local History

- **Auto-Saved** - Last 10 analyses saved
- **Click History** - Review past analyses
- **One-Click Restore** - Load previous results
- **Compare Mode** - Select 2 to compare side-by-side

---

## 🎨 Design System

### Color Palette
- **Plum** - Primary brand color
- **Crimson** - Accent & CTAs
- **Solar Orange** - Energy & highlights
- **Burnt Orange** - Hover states
- **Deep Teal** - Trust & stability

### Animations
- **Count-Up** - Score animations (1.5s)
- **Fade-In** - Smooth view transitions
- **Stagger** - Sequential card appearances
- **Bounce** - Icon micro-interactions
- **Pulse** - Badge emphasis

### Accessibility
- ✅ WCAG AA compliant
- ✅ Keyboard navigation
- ✅ Screen reader friendly
- ✅ `prefers-reduced-motion` support
- ✅ High contrast modes

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Python 3.11+
- Supabase account
- OpenAI API key
- SerpAPI key (optional)

### Environment Variables

**API Service (Railway):**
```env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4.1-mini
SERPAPI_KEY=your_serpapi_key
NEXT_PUBLIC_SUPABASE_URL=https://[project].supabase.co
SUPABASE_SERVICE_ROLE=eyJ...
REDIS_PREFIX=jobmatcher
```

**Web Service (Vercel):**
```env
NEXT_PUBLIC_API_URL=https://api-production-xxxx.up.railway.app
NEXT_PUBLIC_SUPABASE_URL=https://[project].supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
```

### Local Development

1. **Clone the repository**
```bash
   git clone https://github.com/derril-tech/ai-job-resume-matcher.git
   cd ai-job-resume-matcher
```

## 🎯 Feature Highlights

### 13 Production-Ready Features Implemented:

1. ✅ **True Single-Page App** - No routing, pure state-driven UI
2. ✅ **"Try Example" Button** - Instant demo with sample data
3. ✅ **Typing Animations** - Jaw-dropping score reveals
4. ✅ **Local History** - Persistent localStorage with FIFO queue
5. ✅ **Keyboard Shortcuts** - 7 power-user commands
6. ✅ **Progressive States** - 5-step loading with progress bar
7. ✅ **Smooth Animations** - Pure CSS micro-interactions
8. ✅ **Share Functionality** - URL hash encoding/decoding
9. ✅ **PDF Export** - Branded professional reports
10. ✅ **Comparison Mode** - Side-by-side diff view
11. ✅ **Streaming AI** - Real-time ChatGPT-style responses
12. ✅ **AI Suggestions** - Click gaps for improvement ideas
13. ✅ **Resume Rewriter** - Complete optimization with before/after
14. ✅ **Real Dashboard** - Supabase-powered analytics

---

### Compliance
- ✅ GDPR compliant
- ✅ CCPA compliant
- ✅ Privacy-first design
- ✅ Row Level Security (RLS)

---

## 🛠️ Tech Highlights

### Why This Stack?

**Next.js 15.1 + React 19**
- Server Components for optimal performance
- App Router for modern routing
- Built-in image optimization

**FastAPI + Python**
- Async/await for concurrent requests
- Type hints for better DX
- Automatic API documentation

**Supabase**
- Real-time database updates
- Built-in authentication ready
- Row Level Security

**OpenAI GPT-4.1-mini**
- Latest model (2025)
- Cost-effective for production
- Streaming support

---

## 📈 Performance

- ⚡ **Lighthouse Score**: 95+ (Performance, Best Practices, SEO)
- 🎯 **First Load JS**: 182 kB (optimized)
- 📦 **Dashboard Bundle**: 2.96 kB (tiny!)
- 🔄 **API Response**: <2s average
- 🎬 **Animations**: 60 FPS (hardware-accelerated)

---

## 🎓 Learning Resources

Built this project to showcase:
- ✅ Full-stack AI integration
- ✅ Modern React/Next.js patterns (2025)
- ✅ True Single-Page Application architecture
- ✅ Privacy-first analytics
- ✅ Production-ready deployment
- ✅ Beautiful UI/UX design


## 👨‍💻 Creator

**Created by Derril Filemon**

[![GitHub](https://img.shields.io/badge/GitHub-derril--tech-181717?logo=github)](https://github.com/derril-tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Derril%20Filemon-0077B5?logo=linkedin)](https://www.linkedin.com/in/derril-filemon-a31715319)

---

## 🙏 Acknowledgments

- **OpenAI** - For GPT-4.1-mini API
- **SerpAPI** - For job search integration
- **Supabase** - For database & auth infrastructure
- **Railway** - For seamless backend deployment
- **Vercel** - For lightning-fast frontend hosting
- **shadcn/ui** - For beautiful, accessible components
- **Lucide** - For crisp, modern icons

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🗺️ Roadmap

### Completed (14/16 Features) ✅
- [x] True Single-Page App
- [x] "Try Example" with Sample Data
- [x] Typing Animations for Results
- [x] Local History (localStorage)
- [x] Keyboard Shortcuts
- [x] Progressive Analysis States
- [x] Smooth Animations & Transitions
- [x] Share Functionality
- [x] PDF Export
- [x] Comparison Mode
- [x] Streaming AI Responses
- [x] AI Suggestions for Improvements
- [x] Resume Rewriter
- [x] Real Dashboard with Data

### Coming Soon 🚀
- [ ] User Accounts (Supabase Auth)
- [ ] Team Workspaces

---

<div align="center">

**⭐ Star this repo if you find it useful!**

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

[Live App](https://ai-job-resume-matcher.vercel.app/) • [Report Bug](https://github.com/derril-tech/ai-job-resume-matcher/issues) • [Request Feature](https://github.com/derril-tech/ai-job-resume-matcher/issues)

</div>
