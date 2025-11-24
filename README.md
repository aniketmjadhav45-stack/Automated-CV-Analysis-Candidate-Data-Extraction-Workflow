# Automated-CV-Analysis-Candidate-Data-Extraction-Workflow
📌 Workflow Summary

This automation does the following:

Detects new CVs sent to Gmail

Downloads the attached resume file

Extracts important text from the CV (PDF/DOCX)

Uses AI (Google Gemini) to analyze and summarize candidate info

Automatically extracts additional structured fields using the Information Extractor

Cleans & formats all data

Merges everything

Stores data into your database (Airtable / Supabase / Google Sheets)

Everything happens automatically—no manual reading of CVs.

🧩 Detailed Node-by-Node Explanation
🔶 1. Gmail Trigger

Purpose:
Listens for incoming emails that contain CV/resume attachments.

Actions:

Triggers the workflow when a new email arrives

Reads the message metadata

Extracts attached file info

This is the starting point for automated CV processing.

📂 2. Upload File (Google Drive)

Purpose:
Takes the CV attachment and uploads it to Google Drive.

Why?
Google Drive acts as a temporary file storage so that other n8n nodes can easily access the file.

📥 3. Download File

Purpose:
Downloads the uploaded resume from Google Drive for extraction and parsing.

This ensures the file is available locally inside the workflow.

📄 4. Extract from File (PDF / DOCX Extractor)

Purpose:
Extracts raw text from the resume file.

Features:

Supports PDF

Supports DOCX

Removes formatting

Outputs clean text

This text becomes the input for the AI model.

🤖 5. Google Gemini Chat Model

Purpose:
Processes the resume text using AI.

What the AI does:

Understands the CV

Identifies skills, experience, education

Generates human-like summaries

Highlights candidate strengths

Scores or evaluates if designed to do so

This node provides intelligent interpretation beyond simple text extraction.

📨 6. Message a Model

Purpose:
Sends specific prompts to Gemini.

Examples:

“Summarize this CV.”

“Extract candidate strengths.”

“Analyze job relevance.”

This allows you to customize the AI response.

✏️ 7. Edit Fields (Manual)

Purpose:
Clean, rename, or restructure fields coming from AI.

Examples:

Rename CandidateSummary → summary

Fix formats

Remove unwanted text

This prepares everything for final merging.

📑 8. Information Extractor

Purpose:
Extracts strictly structured data such as:

Name

Email

Phone Number

Skills

Experience (years)

Location

Degree

LinkedIn URL

Certifications

Unlike AI summary nodes, this uses pattern-based extraction for accuracy.

🔀 9. JavaScript Code Node

Purpose:
Final cleanup and formatting.

Tasks normally done here:

Normalize field names

Remove null or empty values

Format arrays

Create combined summary fields

Convert extracted lists into comma-separated strings

This produces clean final data.

🔗 10. Merge Node (Append Mode)

Purpose:
Merges data from:

Information Extractor

Gemini AI

JavaScript Cleaned Output

This creates a single complete candidate object.

📝 11. Create Record

Purpose:
Saves everything into your database (Airtable / Supabase / Google Sheets).

Stored data includes:

Personal details

Skills

Work experience

AI-generated insights

Full CV summary

Document link

This becomes your centralized candidate database.

🎯 Final Output

After the workflow runs, you get:

✔ Candidate details extracted
✔ AI summary of CV
✔ Clean + formatted database record
✔ Automatic saving into your system
✔ Zero manual CV reading
