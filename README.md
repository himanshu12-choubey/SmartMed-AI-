
# 💊 SmartMed AI – Medicine Identification System

An AI-powered medicine identification system that extracts medicine names from packaging images using Optical Character Recognition (OCR), Natural Language Processing (NLP), and text matching.

## 🚀 Project Overview

SmartMed AI is an educational prototype designed to identify medicine names from uploaded medicine packaging images.

The system extracts printed text using OCR, matches medicine names against a predefined database, and retrieves additional information from the OpenFDA API when available.

The main objective is to demonstrate how AI and image-processing technologies can help automate medicine information extraction.

<img width="867" height="705" alt="image" src="https://github.com/user-attachments/assets/7029dc4a-d7b5-45b9-be9b-37183e70dfd9" />
<img width="641" height="467" alt="image" src="https://github.com/user-attachments/assets/810931b6-0251-43d2-9346-f4008f636d29" />
<img width="513" height="440" alt="image" src="https://github.com/user-attachments/assets/5b64d595-8cb1-44e3-8914-26bbc6f444bd" />


## ✨ Features

- 📷 Upload medicine packaging images.
- 🔍 Extract medicine text using OCR.
- 🧠 Identify medicine names using fuzzy text matching.
- 💊 Display medicine category and general purpose.
- 🌐 Retrieve additional information through OpenFDA API.
- 📊 Display extracted text and identification results.
- 📁 Export results as a JSON file.
- ⚡ No manually collected training dataset required.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Tesseract OCR | Text extraction |
| Pytesseract | Python OCR integration |
| Pillow | Image processing |
| RapidFuzz | Fuzzy text matching |
| OpenFDA API | External medicine information |
| JSON | Medicine database and result storage |

## 🧠 System Workflow

1. Upload a medicine packaging image.
2. Process and resize the image.
3. Extract printed text using Tesseract OCR.
4. Clean the extracted text.
5. Match medicine names using RapidFuzz.
6. Search the local medicine database.
7. Retrieve additional information using OpenFDA.
8. Display the identification results.
9. Export results into a JSON file.

## 📂 Project Structure

```text
SmartMed-AI/
│
├── SmartMed_AI.ipynb
├── README.md
├── smartmed_results.json
│
└── Sample_Images/
    ├── paracetamol.jpg
    ├── cetirizine.jpg
    └── ibuprofen.jpg
```

## ⚙️ Installation and Setup

### Step 1: Open Google Colab

Visit:

https://colab.research.google.com/

Create a new notebook.

### Step 2: Copy the Project Code

Copy the complete SmartMed AI Python code into a single Colab cell.

### Step 3: Execute the Code

Run the cell and wait for the required libraries to install.

### Step 4: Upload an Image

Upload a clear image of medicine packaging when prompted.

### Step 5: View Results

The system will:
- Extract medicine text.
- Identify possible medicine names.
- Display available medicine information.
- Generate a JSON results file.

## 🔬 Supported Example Medicines

The initial local reference database includes:

- Paracetamol
- Cetirizine
- Ibuprofen
- Amoxicillin
- Azithromycin
- Metformin
- Omeprazole
- Pantoprazole
- Aspirin
- Diclofenac
- Loratadine

The database can be expanded with additional verified entries.

## 🌐 External API

SmartMed AI uses the OpenFDA Drug Label API.

API Documentation:

https://open.fda.gov/apis/drug/label/

The API provides publicly available drug-label information.

API availability and matching records are not guaranteed.

## 🔮 Future Enhancements

- [ ] Develop a Streamlit web dashboard.
- [ ] Add barcode scanning functionality.
- [ ] Add medicine expiry-date extraction.
- [ ] Support multiple languages.
- [ ] Integrate a larger verified medicine database.
- [ ] Add medicine package image classification.
- [ ] Implement a medicine search history.
- [ ] Add explainable AI capabilities.
- [ ] Improve OCR accuracy for low-quality images.

## ⚠️ Limitations and Medical Disclaimer

SmartMed AI is an educational project and is not a medical diagnostic or medicine verification system.

- OCR may incorrectly read medicine names.
- Text matching does not establish medicine identity.
- Packaging images cannot verify the actual contents.
- The system cannot recommend dosage or treatment.
- External API information may be incomplete.

Always verify medicine details with the original packaging and a qualified pharmacist before use.

Never take medicine based solely on this application's output.

## 🎓 Academic Information

**Project Name:** SmartMed AI – Medicine Identification System

**Domain:** Artificial Intelligence and Machine Learning

**Branch:** Computer Science and Engineering

**Programming Language:** Python

**Platform:** Google Colab

**Project Type:** Academic / Mini Project

## 👨‍💻 Author

Developed as a B.Tech Computer Science and Engineering project.

## 📜 License

This project is intended for educational and research purposes.
