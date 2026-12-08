# OMR and MCQ Generation System

A desktop app that writes multiple-choice questions from a PDF and grades scanned answer sheets.

## Features
**MCQ generation**
- Extracts text from a PDF and asks a Groq-hosted Llama model for 1 to 30 questions.
- Saves a question PDF, an answer PDF and an answer-key CSV, each timestamped.

**OMR grading**
- Reads the roll number and 30 answers from a scanned PNG sheet using OpenCV.
- Single sheet: writes a per-question result CSV and a summary CSV.
- Folder: pairs each `name.png` with `name.csv` and writes one summary CSV.

## Quick start
```bash
pip install opencv-python numpy pandas matplotlib PyPDF2 reportlab groq setuptools
python main.py
```
Set your Groq key in `mcq_generation.py`. The model used there (`llama3-8b-8192`) may need to be replaced with a currently available one.

Install the packages above instead of `requirements.txt`, which does not list this project's dependencies.

## Files
| File | Role |
|---|---|
| `main.py` | Tkinter interface |
| `pdf_processing.py` | PDF text extraction (PyPDF2) |
| `mcq_generation.py` | Questions, answers and answer key via Groq |
| `pdf_and_csv_output.py` | PDF (ReportLab) and CSV export |
| `omr_processing.py` | Sheet cropping, thresholding, bubble detection and grading |
| `omr_sheet.pdf` | Blank answer sheet |
| `test_sheet1.png`, `test_sheet1.csv` | Sample scan and answer key |

## Answer key format
```csv
question_no,answer
1,A
2,C
```
Answers are matched exactly, so use uppercase `A` to `D`. Check generated keys before grading.

## How grading works
1. Load the sheet in grayscale and crop four fixed regions: roll number, questions 1–10, 11–20 and 21–30.
2. Apply an inverted binary threshold and find contours.
3. Keep circles that are more than 70% filled.
4. Map each circle's position to a digit or an option, then compare with the key.

Crop coordinates are fixed for the provided sheet layout and scan size. The third roll-number character is always `P`. Intermediate images are shown in Matplotlib windows; close each one to continue.

![Answer sheet](images/omr_sheet.png)

## Screenshots
<details>
<summary>Application windows</summary>

![Main window](images/1.png)
![PDF upload](images/2.png)
![OMR options](images/3.png)
![Upload sheet](images/4.png)
![Upload answer key](images/5.png)
</details>

<details>
<summary>Image processing steps</summary>

![Processing step](images/6.png)
![Processing step](images/7.png)
![Processing step](images/8.png)
![Processing step](images/9.png)
![Processing step](images/10.png)
![Processing step](images/11.png)
![Processing step](images/12.png)
![Processing step](images/13.png)
![Processing step](images/14.png)
![Processing step](images/15.png)
![Processing step](images/16.png)
![Processing step](images/17.png)
![Processing step](images/18.png)
![Processing step](images/19.png)
![Processing step](images/20.png)
![Processing step](images/21.png)
![Processing step](images/22.png)
![Processing step](images/23.png)
</details>
