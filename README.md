# Frugal Quiz Application

A dynamic quiz application with automated testing capabilities.

## Project Structure

```
frugal-quiz/
├─ frontend/
│   ├─ index.html          # Main quiz interface
│   ├─ style.css           # Styling
│   └─ script.js           # Quiz logic
├─ automation/
│   ├─ pom.xml            # Maven configuration
│   └─ src/test/java/
│       └─ QuizAutomationTest.java  # Selenium tests
├─ README.md
├─ recordings/
│   └─ automation_run.mp4  # Demo video (see link below)
└─ report/
    └─ test-report.pdf     # Test execution report
```

## Features

- ✅ Dynamic question loading
- ✅ 30-second timer per question
- ✅ Progress tracking
- ✅ Score calculation
- ✅ Automated testing with Selenium

## Quick Start

### Frontend
```bash
# Navigate to frontend directory
cd frontend

# Open in browser
start index.html
```

### Automation Testing
```bash
# Navigate to automation directory
cd automation

# Run tests
mvn test
```

## Demo Video

🎥 **Automation Demo**: [View Recording](https://drive.google.com/file/d/your-video-id/view)
*Note: Video shows complete automation test execution*

## Test Report

📊 **Test Results**: See `report/test-report.pdf` for detailed test execution results

## Requirements

- **Frontend**: Any modern web browser
- **Automation**: Java 11+, Maven, Chrome browser

## Browser Compatibility

- ✅ Chrome (recommended for automation)
- ✅ Firefox
- ✅ Safari
- ✅ Edge