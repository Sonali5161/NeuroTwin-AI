# 🧠 NeuroTwin AI

<div align="center">

![NeuroTwin AI](https://img.shields.io/badge/NeuroTwin-AI-6366f1?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-16.1.1-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-19.0.0-61dafb?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178c6?style=for-the-badge&logo=typescript)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**An AI-Powered Digital Twin Platform for Alzheimer's Disease Research**

[Features](#-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [API](#-api-documentation) • [Contributing](#-contributing)

</div>

---

## 🌟 Overview

NeuroTwin AI is a cutting-edge digital twin platform designed for Alzheimer's disease progression modeling, drug simulation, and personalized treatment optimization. Built with advanced AI and 3D visualization technologies, it provides researchers and clinicians with powerful tools to understand and predict neurodegenerative disease progression.

### ✨ Key Highlights

- 🧬 **Multimodal Data Fusion** - Integrate MRI, genetic, biomarker, and behavioral data
- 🔮 **Predictive Modeling** - AI-powered disease progression forecasting
- 💊 **Drug Simulation** - Compare treatment outcomes with FDA-approved therapies
- 🎯 **Explainable AI** - SHAP values and Grad-CAM for model interpretability
- 🌐 **Brain Network Analysis** - Interactive 3D brain connectivity visualization
- 👥 **Synthetic Patients** - Generate realistic patient cohorts for research
- 📊 **Treatment Optimization** - Personalized therapy recommendations

---

## 🚀 Features

### 1. **Brain Age Prediction**
Analyze brain age vs chronological age using deep learning models trained on neuroimaging data. Identify regions of accelerated aging and atrophy.

### 2. **Disease Timeline Projection**
Visualize projected cognitive decline over 10 years with MMSE, ADAS-Cog, CDR scores, and MRI atrophy measurements.

### 3. **Interactive 3D Brain Model**
Explore brain anatomy with real-time visualization powered by Three.js and React Three Fiber.

### 4. **Drug Response Simulation**
- **Lecanemab** - Amyloid-beta targeting antibody
- **Donepezil** - Cholinesterase inhibitor
- **Memantine** - NMDA receptor antagonist
- **Placebo** - Control comparison

### 5. **Brain Network Connectivity**
Analyze functional connectivity across 16 brain regions with degradation tracking and centrality metrics.

### 6. **Explainable AI Dashboard**
- Feature importance via SHAP values
- Region-based heatmaps via Grad-CAM
- Genetic risk factor analysis (APOE, TREM2, BIN1, etc.)

### 7. **Similar Patient Matching**
Find similar patient profiles and relevant literature using embeddings-based similarity search.

### 8. **Research Copilot**
AI assistant for literature search, hypothesis generation, and research insights.

---

## 🛠 Tech Stack

### **Frontend**
- **Framework**: Next.js 16.1.1 (App Router + Turbopack)
- **UI Library**: React 19.0.0
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **Components**: shadcn/ui (Radix UI)
- **3D Graphics**: Three.js + React Three Fiber + Drei
- **Animations**: Framer Motion 12
- **Charts**: Recharts 2.15.4

### **Backend & Data**
- **API**: Next.js API Routes
- **Database**: SQLite with Prisma ORM 6.11.1
- **Auth**: NextAuth.js 4.24.11
- **State**: Zustand 5.0.6
- **Server State**: TanStack Query 5

### **UI/UX**
- **Forms**: React Hook Form + Zod
- **Icons**: Lucide React (500+)
- **Drag & Drop**: @dnd-kit
- **Notifications**: Sonner
- **Editor**: MDX Editor
- **Theme**: Dark mode with next-themes

### **Development**
- **Runtime**: Bun (production)
- **Linting**: ESLint 9
- **Image Optimization**: Sharp
- **Deployment**: Standalone output

---

## 📦 Getting Started

### Prerequisites

- Node.js 18+ or Bun 1.3+
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/Sonali5161/NeuroTwin-AI.git

# Navigate to project directory
cd NeuroTwin-AI

# Install dependencies
npm install
# or
bun install

# Set up environment variables
cp .env.example .env

# Initialize database
npm run db:push

# Run development server
npm run dev
```

### Build for Production

```bash
# Build the application
npm run build

# Start production server
npm start
```

The application will be available at `http://localhost:3000`

---

## 🔌 API Documentation

### Base Endpoint: `/api/neuro`

All requests use `POST` method with JSON body.

#### **Brain Age Prediction**
```json
{
  "type": "brain-age",
  "patientId": "PT-245"
}
```

#### **Disease Timeline**
```json
{
  "type": "timeline",
  "patientId": "PT-245"
}
```

#### **Drug Simulation**
```json
{
  "type": "drug-simulate",
  "drug": "lecanemab",
  "timeframe": "18months"
}
```

#### **Explainable AI**
```json
{
  "type": "xai",
  "patientId": "PT-245"
}
```

#### **Brain Network Analysis**
```json
{
  "type": "brain-network",
  "patientId": "PT-245"
}
```

#### **Similar Patients**
```json
{
  "type": "similar-patients",
  "patientId": "PT-245"
}
```

#### **Synthetic Patient Generation**
```json
{
  "type": "synthetic-patient"
}
```

#### **Treatment Optimization**
```json
{
  "type": "treatment-optimize",
  "patientId": "PT-245"
}
```

---

## 📁 Project Structure

```
NeuroTwin-AI/
├── src/
│   ├── app/
│   │   ├── api/              # API routes
│   │   ├── layout.tsx        # Root layout
│   │   └── page.tsx          # Home page
│   ├── components/
│   │   ├── neuro-twin/       # NeuroTwin specific components
│   │   └── ui/               # shadcn/ui components
│   ├── lib/
│   │   ├── db.ts             # Database client
│   │   ├── neuro-store.ts    # Zustand state
│   │   └── utils.ts          # Utilities
│   └── hooks/                # Custom React hooks
├── prisma/
│   └── schema.prisma         # Database schema
├── public/                   # Static assets
├── .env                      # Environment variables
└── package.json
```

---

## 🎨 Screenshots

> Add screenshots of your application here

---

## 🧪 Research Applications

- **Clinical Trials**: Predict patient outcomes and optimize enrollment
- **Drug Development**: Simulate therapeutic interventions
- **Personalized Medicine**: Tailor treatment plans to individual patients
- **Biomarker Discovery**: Identify novel predictive features
- **Education**: Train healthcare professionals on disease progression

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Alzheimer's Disease Neuroimaging Initiative (ADNI)** for research insights
- **React Three Fiber** community for 3D visualization tools
- **shadcn/ui** for beautiful component primitives
- **Vercel** for Next.js framework

---

## 📧 Contact

**Sonali** - [@Sonali5161](https://github.com/Sonali5161)

**Project Link**: [https://github.com/Sonali5161/NeuroTwin-AI](https://github.com/Sonali5161/NeuroTwin-AI)

---

<div align="center">

Made with ❤️ for Alzheimer's Research

⭐ Star this repo if you find it useful!

</div>
