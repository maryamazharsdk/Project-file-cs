# PhishVision
### Explainable AI-Based Hybrid Phishing Detection System Using Machine Learning and Threat Intelligence

## Project Overview

PhishVision is a web-based cybersecurity application developed to detect potentially malicious URLs and phishing emails using Machine Learning and Threat Intelligence.

The system combines a Random Forest classifier for URL detection and Logistic Regression with TF-IDF vectorization for email detection. It also integrates URLhaus to verify suspicious URLs and provides understandable explanations for detection results.

**Project Status:** Developed – Local Deployment (Not publicly hosted).

## Features

- **URL Phishing Detection:** Uses a trained Random Forest model to classify URLs.
- **Email Phishing Detection:** Uses TF-IDF and Logistic Regression to analyze email content.
- **Embedded URL Extraction:** Extracts and analyzes URLs found inside submitted emails.
- **Typosquatting Detection:** Identifies suspicious lookalike domain patterns.
- **Threat Intelligence:** Integrates URLhaus for online and offline malicious URL verification.
- **Detection Explanations:** Provides reasons behind classification results.
- **User Authentication:** Registration, login, and logout functionality.
- **Scan History:** Stores previous scanning records.
- **Dashboard:** Displays scanning statistics.
- **Analytics:** Presents graphical analysis using Chart.js.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Flask | Backend web framework |
| Scikit-learn | Machine Learning |
| Random Forest | URL classification |
| Logistic Regression | Email classification |
| TF-IDF | Email text processing |
| SQLite | Database |
| HTML, CSS, JavaScript | Frontend |
| Chart.js | Data visualization |
| URLhaus | Threat Intelligence |
| Pandas and NumPy | Data processing |
| Joblib | Model storage and loading |

## Installation and Setup Guide

PhishVision currently runs locally using Flask. It does not require a public hosting service or domain name.

### Prerequisites

- Windows 10/11
- Python compatible with the project dependencies
- Visual Studio Code (recommended)
- Internet connection for online URLhaus checks

### Step 1: Download the Project

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Alternatively, download the repository as a ZIP file and extract it.

### Step 2: Open the Project

Open the `AI_Phishing_Detection` project folder in Visual Studio Code.

Open its integrated terminal.

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it using PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the environment again.

### Step 4: Install Dependencies

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

Start the Flask server:

```bash
python app.py
```

### Step 6: Open PhishVision

Open your web browser and visit:

```text
http://127.0.0.1:5000
```

You can now register an account, log in, scan URLs and emails, and access the dashboard, history, and analytics.

To stop the application, press `Ctrl + C` in the terminal.

## Machine Learning Models

**URL Detection**
- Algorithm: Random Forest Classifier.
- Input: Extracted URL features.
- Output: URL classification.

**Email Detection**
- Algorithm: Logistic Regression.
- Feature extraction: TF-IDF.
- Input: Email text.
- Output: Email classification.

## Model Evaluation Results

The project report presents the following evaluation results:

| Metric | URL Model | Email Model |
|---|---:|---:|
| Accuracy | 99.53% | 98.66% |
| Precision | 99.74% | 97.82% |
| Recall | 99.14% | 99.52% |
| F1-Score | 99.44% | 98.66% |
| ROC-AUC | 0.9971 | 0.9988 |

*These results are based on the selected evaluation datasets and do not guarantee the same performance on all real-world URLs and emails.*

## Project Documentation

For detailed information about the project, system architecture, implementation, datasets, evaluation, testing, and limitations, see:

**PhishVision_Project_Documentation.pdf**

## Project Team

**Khwaja Fareed University of Engineering & Information Technology**  
Rahim Yar Khan, Pakistan

| Group Member | Registration Number |
|---|---|
| Saba Nasir | INFT242101016 |
| Amna Shafique | INFT242101039 |
| Maryam Azhar | INFT242101040 |

**Section:** INFT-6A  
**Subject:** Cyber Security-Lab  
**Submitted to:** Mr. Huzaifa Maqbool

## Important Notes

- This project is currently designed to run on a local computer.
- Required trained model files and other project resources must be included before running the application.
- URLhaus online verification requires internet access.
- Offline verification depends on the availability of the local threat database.
- Detection results are intended to assist users and should not be treated as a guarantee that a website or email is safe.

## Future Enhancements

- Cloud-based deployment.
- Improved zero-day phishing detection.
- Additional threat intelligence integrations.
- Real-time browser protection.
- Multilingual phishing email detection.

## License

Developed for academic and educational purposes.
