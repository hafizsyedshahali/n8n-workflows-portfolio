# AI HeadHunter

Finds candidates for a role on LinkedIn and scores each profile against the role, so a recruiter reviews a ranked shortlist instead of reading every profile by hand. A Google search finds public LinkedIn profiles, a scraper reads each profile, and Claude scores the candidate with strict, written criteria. Every result is saved to Google Sheets with the scores and a short reason.

Built for a recruitment client as a freelance project.

## How it works

```mermaid
flowchart LR
    A[Schedule, every 10 min] --> B[Job orders sheet]
    B --> C[Gemini: search keywords]
    C --> D[Parse JSON]
    D --> E[Apify Google search]
    E --> F[Wait, get results]
    F --> G[Split results]
    G --> H[Skip links already in the sheet]
    H --> I[Clean profile URL]
    I --> J[Apify LinkedIn profile scraper]
    J --> K{Profile read?}
    K -- yes --> L[Claude scoring agent]
    L --> M[Candidates sheet]
    K -- no --> N[Failed sheet]
    X[Job requirements form] --> Y[Form responses sheet]
```

1. A schedule trigger runs every 10 minutes and reads the job orders from Google Sheets (filtered on the Status column).
2. Gemini turns the job title, location and exclusions into search keywords, a location string and up to 10 negative keywords, returned as JSON. A Code node parses it.
3. The Apify Google Search Scraper runs a `site:fr.linkedin.com/in` search. After a wait, the workflow fetches the result set and splits it into one item per profile link.
4. The links are compared with the "Deep Search Candidates" sheet, and only links that are not in the sheet yet go on, so a profile already scored is not scored again.
5. A Code node cleans each URL, and the Apify LinkedIn Profile Scraper reads the profile (title, company, About, experience, skills, education, languages).
6. If the scraper returns no name, the link and the error go to a "Failed" sheet.
7. Otherwise the AI Evaluation Agent (Claude, with a structured output parser) scores the candidate from 0 to 100 on title, industry, years of experience, About, job description, skills and education. It combines them into a global score with fixed weights and caps (for example, candidates from unrelated industries cannot score high), and writes one or two sentences of reasoning.
8. The candidate's data, the scores and the reasoning are saved to the "Deep Search Candidates" sheet.

A separate n8n form ("Job Requirements Form") records new job requirements (title, description, industry, minimum years, location, exclusions) in the "Form Responses" sheet.

The scoring prompt is kept as a worked example for one search: an artistic director for a luxury resort-wear fashion house in Paris. Edit it for your own role.

## Integrations

- n8n Schedule Trigger, n8n Form Trigger, Code, HTTP Request, Merge, If, Wait
- Google Sheets (job orders, candidates, failed profiles, form responses)
- Google Gemini (search keywords)
- Anthropic Claude (candidate scoring, through an n8n AI Agent with a structured output parser)
- Apify: Google Search Scraper and a LinkedIn Profile Scraper

## Setup

1. Import `workflow.json` into n8n.
2. Create credentials for Google Sheets, Google Gemini and Anthropic, then select them in the nodes (placeholders `YOUR_GOOGLE_SHEETS_CREDENTIAL`, `YOUR_GOOGLE_GEMINI_CREDENTIAL`, `YOUR_ANTHROPIC_CREDENTIAL`).
3. Replace these placeholders:
   - `{{APIFY_API_TOKEN}}` in the three HTTP Request nodes ("Find Profile Links", "Deep Scraper", "Get Scraper Results");
   - `{{GOOGLE_SHEET_ID_CANDIDATES}}`: a spreadsheet with the tabs "Deep Search Candidates" (profile links in column B) and "Form Responses";
   - `{{GOOGLE_SHEET_ID_JOB_ORDERS}}`: a spreadsheet with the tabs "Sheet1" (the job orders, with a Status column) and "Failed".
4. Edit the search query in "Find Profile Links" and the scoring criteria in "AI Evaluation Agent" for the role you are hiring for.

## Results

Processed 1,000+ LinkedIn profiles. The client reviewed the results and reported 90%+ accuracy.

## Limitations

- The search query in "Find Profile Links" is written for one role. The keywords that Gemini generates are not yet passed into it, so the query has to be edited by hand for each new role.
- The form stores new requirements in its own sheet; the scheduled search reads the job orders sheet.
- It relies on third-party scrapers of LinkedIn pages. Check LinkedIn's terms and data protection law (GDPR for candidates in the EU) before running it, and keep the candidate data only as long as the search needs it.
- Scores come from a language model. They rank candidates for a recruiter to review; they are not a hiring decision.
