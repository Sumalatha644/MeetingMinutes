# Automatic Meeting Minutes Generator

An AI-powered web application that automatically generates structured meeting minutes from text conversations and audio recordings.

## Project Overview

The Automatic Meeting Minutes Generator helps users convert lengthy meeting conversations into organized and meaningful meeting minutes. It uses AI-based summarization and speech recognition to identify important discussions, decisions, action items and deadlines.

The application provides a simple interface where users can enter meeting conversations or upload audio recordings and generate meeting minutes.

## Features

- User Registration and Login
- Text-Based Meeting Input
- Audio File Upload
- Speech-to-Text Conversion
- Automatic Meeting Summarization
- Decision Extraction
- Action Item and Deadline Extraction
- Structured Meeting Minutes Generation
- PDF Download
- Meeting History Management
- Progressive Web App (PWA) Support

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core Programming Language |
| Flask | Backend Web Framework |
| HTML | Web Page Structure |
| CSS | User Interface Design |
| JavaScript | Frontend Functionality |
| Groq API | AI-Based Processing |
| Whisper Large V3 Turbo | Speech-to-Text Conversion |
| Neon PostgreSQL | Cloud Database |
| psycopg2 | Database Connectivity |
| ReportLab | PDF Generation |
| Git and GitHub | Version Control |
| Render | Application Deployment |

## System Requirements

- Python 3.x
- Visual Studio Code
- Internet Connection
- Groq API Key
- Neon PostgreSQL Database

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Sumalatha644/MeetingMinutes.git
```

### 2. Navigate to the Project Folder

```bash
cd MeetingMinutes
```

### 3. Create a Virtual Environment

```bash
python3 -m venv .venv
```

### 4. Activate the Virtual Environment

For macOS/Linux:

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file in the project folder and add:

```env
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=your_neon_postgresql_connection_string
```

Replace the example values with your own credentials. Never upload your actual API key or database password to GitHub.

### 7. Run the Application

```bash
PORT=5001 python3 app.py
```

### 8. Open in Browser

Visit:

http://127.0.0.1:5001

## Project Structure

```text
MeetingMinutes/
│
├── app.py
├── requirements.txt
├── .env
│
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   └── meeting_details.html
│
├── static/
│   ├── manifest.json
│   ├── service-worker.js
│   ├── icon-192.png
│   └── icon-512.png
│
├── uploads/
│
└── README.md
```

## Working Process

1. The user logs into the application.
2. The user enters a meeting conversation or uploads an audio recording.
3. Audio recordings are converted into text using Whisper through Groq API.
4. The conversation is processed to identify important information.
5. AI generates a concise meeting summary.
6. Decisions, action items and deadlines are organized into meeting minutes.
7. The generated minutes can be downloaded as a PDF.
8. Meeting records are stored in the database for future access.

## Deployment

The application is deployed using Render.

The Neon PostgreSQL database is used for cloud-based data storage.

## Future Enhancements

- Support for additional document formats.
- Improved meeting analysis and information extraction.
- Multiple language support.
- Enhanced user interface.
- Advanced meeting analytics.

## Author

**Developed as a B.Tech Computer Science and Engineering Mini Project.**

## License

This project is developed for academic and educational purposes.
