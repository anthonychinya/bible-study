# Bible Study

Generative AI-assisted web application for structured guided Bible study.
Built for the BELLS Institute of Higher Learning SCTP Diploma in
AI-Powered Software Engineering (Module 8: Problem Solving for IT
Professionals) project assessment.

## Run it

Open `bible-study.html` in any modern browser. No build step and no
server are needed. (Or serve it locally, e.g. `python3 -m http.server`.)

## What it includes

- 12 guided study modes: Bible in a Year, Parable Study, Verse of the
  Day, Topical Study, Devotional, Socratic Study, Deep Study, Chat with
  a Character, Tell a Story, Find Passages, Defend the Faith, Walk the
  Tabernacle — plus Ask Anything and Book Study.
- Conversational study with Bible characters, including Abraham
  (first-person, grounded in Genesis 11–25).
- Scripture cards quoting verbatim public-domain KJV/WEB text with a
  translation switcher. NIV/ESV text is not reproduced (copyrighted).
- Strong's Greek/Hebrew word studies, Book Context panels, a session
  library, and Report an issue with a review log.
- Account & AI settings: connect your own AI account (Claude, ChatGPT,
  Gemini, Grok, or Copilot via Azure OpenAI) with your own API key.
  Keys are kept in the page's memory for the session only. Every live
  answer still carries Bible references, falling back to the curated
  study library if a call fails.
- Study goals: accuracy and soundness, a Bible reference in every
  response, relevance.

## Notes

- No API keys are included in this repository. Never commit one.
- Live AI is optional; without a connected account the app answers from
  its curated, verified study library.
