# 📧 EmailSpamDetection – AI-Powered Email Spam Detection System

EmailSpamDetection is an AI-powered email security platform designed to identify and classify spam, phishing, and suspicious email messages. It combines Machine Learning, Natural Language Processing (NLP), and intelligent threat analysis techniques to help users identify potentially harmful emails and improve email security.

## 🚀 Key Features

- **AI-Powered Email Detection:** Identifies spam, phishing, suspicious, and legitimate email messages.
- **Machine Learning Classification:** Uses Logistic Regression to calculate email risk probabilities.
- **NLP-Based Analysis:** Detects suspicious keywords, urgency, grammar patterns, and credential requests.
- **Phishing URL Detection:** Identifies suspicious URLs and potentially malicious links.
- **Lookalike Domain Detection:** Detects domain impersonation and homograph attacks.
- **QR Code Scanning:** Analyzes QR codes for potentially suspicious destinations.
- **Screenshot Analysis:** Extracts text and URLs from uploaded screenshots using OCR.
- **PDF Scanning:** Extracts and analyzes email-related content from PDF documents.
- **Scan History:** Maintains previous scan records.
- **User Authentication:** Supports secure user authentication.
- **Threat Intelligence Integration:** Connects with external security services to improve detection accuracy.

## 🛠️ Tech Stack

### Frontend
- React 18
- TypeScript
- Vite
- Tailwind CSS
- Framer Motion
- shadcn/ui
- Recharts
- Lucide Icons

### Backend
- Vercel Serverless Functions
- Firebase Authentication
- Cloud Firestore

### AI / Machine Learning
- Logistic Regression
- Natural Language Processing (NLP)
- Tesseract.js (OCR)
- PDF.js
- HTML5 QR Code Scanner

### Security Integrations
- VirusTotal
- Google Safe Browsing
- PhishTank
- IPQualityScore
- Cloudmersive
- URLhaus

## 🏗️ Project Architecture

The application follows a frontend-backend architecture:

1. **User Input:** Users submit email content, URLs, screenshots, QR codes, or PDF documents.
2. **Content Extraction:** Text and URLs are extracted using NLP, OCR, and document-processing techniques.
3. **ML Detection:** The classification engine analyzes extracted information and calculates risk probabilities.
4. **Threat Intelligence:** External security APIs provide additional threat information.
5. **Risk Assessment:** The system combines detection results and identifies potential threats.
6. **Result Visualization:** Displays detection results, risk levels, and detailed security indicators.

## 📂 Project Structure

```text
EmailSpamDetection/
├── api/
│   ├── detect-phishing.ts
│   └── test-api-connections.ts
├── src/
│   ├── components/
│   ├── pages/
│   ├── lib/
│   └── hooks/
├── public/
├── vercel.json
├── vite.config.ts
└── package.json
```

## ⚙️ Installation and Setup

### Prerequisites
- Node.js 18+
- npm or yarn
- Git

### Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Navigate to the Project

```bash
cd EmailSpamDetection
```

### Install Dependencies

```bash
npm install
```

### Start Development Server

```bash
npm run dev
```

Open the local development URL displayed in your terminal.

## 🔐 Environment Configuration

Configure the required API keys and Firebase environment variables in your deployment environment.

Never expose private API keys or credentials in your source code or public repository.

## ☁️ Deployment

The application can be deployed using Vercel.

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Configure the required environment variables.
4. Deploy the application.

## 🎯 Project Objective

The primary objective of EmailSpamDetection is to develop an intelligent email security solution that uses machine learning and NLP techniques to detect spam and phishing-related threats, helping users make safer decisions when handling digital communications.

## 📌 Future Enhancements

- Improved spam classification accuracy.
- Advanced NLP-based email analysis.
- Real-time email threat monitoring.
- Enhanced phishing detection.
- Detailed analytics and reporting.
- Integration with popular email platforms.

## 📝 License

This project is developed for educational and research purposes.

---

**Developed with ❤️ to make digital communication safer.**
