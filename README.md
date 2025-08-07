# Learning Path Generator with Model Context Protocol (MCP) 🚀

> **An intelligent Streamlit-powered web application that creates personalized learning paths using the Model Context Protocol (MCP) with seamless third-party integrations.**

![Learning Path Generator Banner](https://img.shields.io/badge/Learning%20Path%20Generator-MCP%20Integration-4285F4?style=for-the-badge&logo=streamlit&logoColor=white)

## 🔧 Project Overview

This application leverages the Model Context Protocol (MCP) to generate tailored learning experiences by integrating with YouTube, Google Drive, and Notion. Built with Streamlit, it provides an intuitive interface for creating comprehensive learning plans that adapt to your goals and timeline.

The system orchestrates multiple APIs through MCP to deliver rich, multimedia learning paths with automated content curation and progress tracking capabilities.

---

## 🛠 Tech Stack

- **Python 3.10+** (Core Runtime)
- **Streamlit** (Web Application Framework)
- **Model Context Protocol (MCP)** (Integration Layer)
- **Google AI Studio API** (AI-Powered Content Generation)
- **Pipedream** (Workflow Automation & API Orchestration)
- **YouTube API** (Video Content Integration)
- **Google Drive API** (Document Storage & Management)
- **Notion API** (Note Organization & Tracking)

---

## 📁 Project Structure

```
learning-path-generator/
├── app.py                  # Main Streamlit application
├── utils.py                # Utility functions and helper methods
├── prompt.py               # AI prompt templates and configurations
├── requirements.txt        # Project dependencies
├── README.md              # Project documentation
└── .gitignore             # Git exclusions
```

---

## ✨ Features

- 🎯 **Personalized Learning Paths** - Generate custom learning plans based on your specific goals and timeline
- 🎥 **YouTube Integration** - Curated video content recommendations aligned with learning objectives
- 📁 **Google Drive Support** - Seamless document storage and resource management
- 📝 **Notion Integration** - Advanced note-taking and progress tracking capabilities
- 🚀 **Real-time Progress Tracking** - Monitor your learning journey with interactive dashboards
- 🎨 **User-friendly Interface** - Clean, intuitive Streamlit-based web application
- 🔐 **Secure API Management** - Protected configuration and authentication handling

---

## 🚀 Quick Start Guide

### Prerequisites

Ensure you have the following before proceeding:
- Python 3.10 or higher installed
- Google AI Studio API Key
- Pipedream account with configured URLs for integrations

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/learning-path-generator.git
cd learning-path-generator
```

### 2. Create Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the Application

```bash
streamlit run app.py
```

The application will be available at `http://localhost:8501`

---

## 🔐 Configuration

### Required API Keys & URLs

1. **Google AI Studio API Key** - For AI-powered content generation
2. **Pipedream Integration URLs:**
   - YouTube integration (Required)
   - Google Drive OR Notion integration (Choose based on preference)

### Setup Instructions

1. Navigate to the application sidebar after launching
2. Enter your Google AI Studio API key
3. Configure your Pipedream URLs for desired integrations
4. Select your preferred secondary tool (Drive or Notion)
5. Save configuration and start generating learning paths

---

## 📚 Usage Guide

### Creating Your First Learning Path

1. **Configure APIs** - Add your API keys and Pipedream URLs in the sidebar
2. **Select Tools** - Choose between Google Drive or Notion for organization
3. **Set Learning Goal** - Enter your objective (e.g., "Master Python fundamentals in 2 weeks")
4. **Generate Path** - Click "Generate Learning Path" for your personalized plan
5. **Track Progress** - Use the integrated tools to monitor your advancement

### Example Learning Goals

- "Learn machine learning basics in 30 days"
- "Master React.js for web development in 1 month"
- "Understand data structures and algorithms for interviews"
- "Build proficiency in digital marketing strategies"

---

## 🔧 Advanced Features

### MCP Integration Benefits

- **Unified API Management** - Centralized handling of multiple service integrations
- **Automated Workflows** - Streamlined content curation and organization
- **Scalable Architecture** - Easy addition of new learning platforms and tools
- **Secure Authentication** - OAuth and API key management through MCP layer

### Customization Options

- Adjustable learning timelines and intensity levels
- Multiple content format preferences (video, text, interactive)
- Integration flexibility with preferred productivity tools
- Personalized difficulty progression algorithms

---

## 🤝 Contributing

We welcome contributions to enhance the learning path generation experience! Please feel free to submit issues, feature requests, or pull requests.

### Development Setup

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👩‍💻 Author

**Roobhasri S.**  
B.Tech AI & Data Science | Sri Shakthi Institute of Engineering & Technology  
[LinkedIn](https://linkedin.com/in/roobhasri) • [GitHub](https://github.com/roobhasri)

---

## 🎯 Roadmap

- [ ] Integration with additional learning platforms (Coursera, Udemy)
- [ ] Advanced analytics and learning insights
- [ ] Mobile application development
- [ ] Community features and peer learning
- [ ] AI-powered assessment and certification tracking

---

*Crafted with ❤️ and innovation in the pursuit of personalized learning experiences*
