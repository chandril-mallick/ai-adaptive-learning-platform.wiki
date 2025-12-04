# Getting Started

## 📋 Prerequisites

- **Python 3.8+**
- **Node.js 16+**
- **Webcam** (for emotion analysis)
- **Git**

## 🚀 Installation

### Option 1: Docker (Recommended)

```bash
# Clone the repository
git clone [https://github.com/chandril-mallick/ai-adaptive-learning-platform.git](https://github.com/chandril-mallick/ai-adaptive-learning-platform.git)
cd ai-adaptive-learning-platform

# Start with Docker Compose
docker-compose up -d

# Initialize sample data
docker-compose exec backend python init_sample_data.py

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:8000