# ResumeMatch Pro

A fully-featured AI-powered resume-job matching web application built with React, TypeScript, and Tailwind CSS. This tool helps job seekers optimize their resumes for specific job descriptions using advanced text analysis and ATS-friendly recommendations.

## 🚀 Features

### Resume Input
- **Drag & Drop PDF Upload**: Support for PDF files up to 5MB
- **Manual Text Input**: Paste resume text directly with live preview
- **OCR Simulation**: Handles scanned PDFs with noise simulation
- **Sample Resumes**: Includes 3 sample resumes (High/Medium/Low match) for testing
- **Logo Upload**: Optional company/personal logo for reports

### Job Description Input
- **Text Input**: Paste job descriptions directly
- **Sample JDs**: Pre-loaded realistic job descriptions (ML Engineer, Python Backend Dev)
- **Clear Function**: Reset all fields with one click

### Advanced Matching Algorithm
- **TF-IDF + Cosine Similarity**: Sophisticated text matching between resume and JD
- **Skills Analysis**: Predefined skill database with 30+ technical skills
- **Weighted Scoring**: 60% text similarity + 40% skills match
- **Realistic Scoring**: Prevents 0% scores for short resumes

### ATS Optimization
- **Section Detection**: Identifies missing resume sections (Skills, Experience, Projects, Education)
- **Actionable Recommendations**: Specific improvement suggestions
- **Keyword Analysis**: Highlights important terms for ATS compatibility

### Interactive UI/UX
- **Animated Score Display**: Dynamic score counter with color changes after 3 seconds
- **Skill Pills**: Green (matched) and red (missing) skill tags
- **Loading Animations**: Smooth spinners during analysis
- **Expandable Sections**: Collapsible recommendations
- **Professional Dark Theme**: Modern, ATS-focused design
- **Responsive Design**: Works on mobile and desktop

### PDF Report Generation
- **Comprehensive Reports**: Score breakdown, skills analysis, recommendations
- **Logo Integration**: Includes uploaded logos in reports
- **Professional Formatting**: Clean, printable PDF output
- **Client-side Generation**: No server required

## 🛠️ Technology Stack

- **Frontend**: React 19 + TypeScript + Vite
- **Styling**: Tailwind CSS v4
- **Animations**: Framer Motion
- **PDF Processing**: PDF.js for text extraction
- **PDF Generation**: jsPDF for report creation
- **File Upload**: React Dropzone
- **Text Analysis**: Custom TF-IDF implementation
- **Routing**: React Router DOM
- **Icons**: Lucide React

## 📦 Installation & Setup

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation
```bash
# Clone the repository
git clone <repository-url>
cd resume-match-pro

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Deployment
The app is configured for easy deployment to Vercel:

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# For production deployment
vercel --prod
```

## 🎯 Usage

1. **Upload Resume**: Drag & drop a PDF or paste resume text
2. **Enter Job Description**: Paste the target job description
3. **Analyze**: Click analyze to get AI-powered matching results
4. **Review Results**: Check match score, skills analysis, and recommendations
5. **Download Report**: Generate a professional PDF report

### Sample Data
The app includes sample resumes and job descriptions for testing:
- **High Match**: Senior developer with relevant experience
- **Medium Match**: Junior developer with some matching skills
- **Low Match**: Recent graduate with basic skills

## 🔧 Algorithm Details

### Text Similarity Calculation
- Tokenization with stop-word removal
- Term frequency analysis
- Inverse document frequency weighting
- Cosine similarity computation

### Skills Matching
- Predefined database of 30+ technical skills
- Case-insensitive matching
- Partial string matching support

### Scoring Formula
```
Overall Score = (Text Similarity × 0.6) + (Skills Match × 0.4)
```

### Minimum Score Guarantee
- Short resumes (<300 chars) get minimum 15% score
- Prevents unrealistic 0% scores

## 🎨 Design Philosophy

- **Professional**: ATS-focused color scheme and typography
- **Accessible**: High contrast ratios and clear navigation
- **Interactive**: Smooth animations and transitions
- **Mobile-First**: Responsive design for all devices
- **Performance**: Client-side processing, no external APIs

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

For questions or issues, please open an issue on GitHub.

---

**Built with ❤️ for job seekers and recruiters worldwide**
