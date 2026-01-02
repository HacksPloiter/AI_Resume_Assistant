# AI Resume Assistant

**AI Resume Assistant** is a Streamlit-based application that helps job seekers create tailored resumes and cover letters using generative AI. It evaluates resume-job fit, detects skill gaps, and offers professional suggestions.

---

## Features

### Resume-Job Match Score
- Uses **TF-IDF** vectorization and **cosine similarity** to score a resume against a job description.
- Checks if a resume alignment is strong enough (>70% has been set as a good score).

### Helps in upskilling.
- Highlights missing skills from the resume suggesting necessary upskilling.
- Identifies what's **missing** in the resume using NLP & regex techniques.

### Resume Tailoring (Smart Phrase + GPT)
- Paraphrases the bullet point into professionally written **bullet templates**.
- Uses **GPT-3.5**, making the resume impactful and ATS-friendly.

### Cover Letter Generator
- Creates a customized cover letter from the resume.
- Highlights key achievements aligned to the target role.
- Uses GPT to adapt tone and format (e.g., formal, concise).

### Smart Summary Report
- Resume Match Score
- Matched vs. Missing Skills
- Resume Readiness Rating (Out of 5)
- Suggested Next Steps

---

## Technologies Used

- `Python` (core logic)
- `Streamlit` (frontend)
- `Scikit-learn` (TF-IDF vectorization)
- `Open GPT-3.5 API` (generative enhancement)
- `PyPDF2` & `python-docx` (file reading)
- `Regex + NLTK` (keyword extraction)
- `Cosine Similarity` (resume-job fit)
- `Smart Phrase Bank` (resume coaching)

---

## Target Audience

- **Students / Entry-level professionals** (ages 21–30)
- **Career switchers / Mid-level professionals** (ages 30–45)
- **Universities & Career Centers** (B2B opportunity)

---

## How It Works

1. **Upload** your resume and job description.
2. System:
   - Extracts text
   - Vectorizes documents using TF-IDF
   - Calculates similarity
   - Detects missing skills
   - Enhances resume bullets
   - Generates cover letter
3. **Output**:
   - Tailored content
   - Match score
   - Final summary report

---

## Future Enhancements

- iOS/Android/Desktop apps
- Multi-language support
- A/B testing on bullet styles
- Subscription-based premium features
- Social sharing & referral tools

---

## Folder Structure

AI-Resume-Assistant/
</br>
├── main terminal.py            # CLI version (testing/core logic)
</br>
├── Streamlit app.py            # Streamlit web UI
</br>
├── Report - AI Resume Assistant.pdf  # Full project documentation
</br>
├── AI Resume Assistant Presentation  # Pitch-style presentation

---

## License/Disclaimer

This project is for educational and demonstration purposes only.

---

## Acknowledgements

- OpenAI for the GPT API
- Scikit-learn for NLP tooling
- Streamlit for rapid prototyping
