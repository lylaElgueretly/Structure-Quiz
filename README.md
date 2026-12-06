# Structure and Punctuation Quiz

Year 7 English quiz: how writers use sentence structure and punctuation in **build-ups** (fiction) and **non-chronological reports** (non-fiction).

- 16 multiple-choice questions, each based on a short practice text
- Pupils see their score only, then choose to try again or finish
- Correct answers are shown only for wrong answers, and only after the pupil finishes
- Once answers are shown, the pupil cannot submit again
- Pupils can download a PDF of the questions with their answers
- Every attempt is saved to the teacher's Google Sheet, one column per question

## Setup

The answer key is kept in a Google Apps Script, **not** in this repository, so pupils cannot find it here.

1. Create a blank Google Sheet. Open **Extensions > Apps Script**, delete what is there, paste in `quiz-backend.gs` (kept privately by the teacher), and save.
2. Choose `setup` in the function list and click **Run**. Allow access.
3. **Deploy > New deployment >** cog **> Web app**. Execute as: **Me**. Who has access: **Anyone**. Deploy and copy the link ending in `/exec`.
4. In `index.html`, paste that link between the quotes in `var API_URL = '';` and commit.
5. Turn on GitHub Pages: **Settings > Pages > Deploy from a branch > main / (root)**.

## The Google Sheet

| Tab | Contents |
|---|---|
| Responses | One row per attempt, the letter chosen for Q1 to Q16 |
| Marks | One row per attempt, 1 or 0 for Q1 to Q16 |
| Summary | One row per pupil: attempt scores, final score, whether answers were revealed |
| Answer key | Correct letter for each question |

Pupils are identified by student ID. With access set to Anyone, Google does not share pupils' email addresses, so check the Summary tab for duplicate or unexpected IDs.
