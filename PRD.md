# PRD: (Project Name)

Author: (your name)
Date: (YYYY-MM-DD)

---

## 1. One-Line Summary

(What is this app, in one sentence? Example: "An app where I log the manhwa I read and AI summarizes the plot for me.")

---

## 2. Why Am I Building This?

- A problem or annoyance I have: (Example: I read so many manhwa that I forget what I have already read.)
- How this app makes things better: (Example: I can keep everything in one place and search it by genre.)

---

## 3. Who Will Use It?

| User | When they use it |
|------|------------------|
| (Example: me and my friends) | (Example: after finishing a manhwa, to leave a rating and a note) |
| (optional) | (optional) |

---

## 4. Core Features

Write **at most 5 features**. The more you list, the harder it is to finish.

### 4.1 (Feature name 1)

- What the user does: (Example: types a title, rating, and note, then clicks Save)
- What the app does: (Example: adds the entry to the list and shows it)

### 4.2 (Feature name 2)

- What the user does:
- What the app does:

### 4.3 AI Feature (required)

- What the user does: (Example: pastes a plot and clicks the "Summarize" button)
- What the AI does: (Example: writes a three-line summary)
- Draft prompt for the AI: (Example: "Summarize the following text in three lines so a middle school student can read it easily.")
- If the AI fails or gives a strange answer: (Example: show a "Try again" button)

### 4.4 (Feature name 4, optional)

### 4.5 (Feature name 5, optional)

---

## 5. Screens

(List how many screens there are and what is on each one. You may also attach a photo of a hand-drawn sketch.)

| Screen name | What is on it |
|-------------|---------------|
| (Example: Home) | (Example: recent entries list, "Add new" button) |
| (Example: Add New) | (Example: input fields, Save button) |
| (Example: AI Helper) | (Example: text box, Summarize button, result box) |

---

## 6. Data to Store

(List the information the app must remember. Also note whether it must still be there after a refresh.)

| Information | Example | Type (text / number / date / choice) |
|-------------|---------|---------------------------------------|
| (Example: title) | (Example: Solo Leveling) | text |
| (Example: rating) | (Example: 5) | number |

---

## 7. Plan by Stage

Only plan what you can finish within class time.

### Stage 1 (MVP): Must-have

- (Example: add an entry, view the list)

### Stage 2: AI feature

- (Example: AI summary button)

### Stage 3: If time is left

- (Example: genre filter, edit/delete)

---

## 8. Definition of Done

The project is finished when you can check every box below.

- [ ] The core features work without errors
- [ ] The AI feature works, and a clear message appears when it fails
- [ ] Data is still there after closing and reopening the app (if it applies)
- [ ] A friend can use the app without any explanation
- [ ] (Add a criterion that only applies to your project)

---

## 9. Out of Scope

(List what you are deliberately leaving out this time. Example: login, payments, image upload)

- 
- 

---

## 10. Open Questions

| Question | My thinking | Decision (after talking with teacher) |
|----------|-------------|----------------------------------------|
| (Example: Should the AI also draw pictures?) | (Example: Text summaries alone might be enough.) | TBD |

---

## Appendix: Dev Environment (decide together with your teacher)

- Language: Python
- UI: Streamlit (no HTML/CSS/JS)
- AI: (Example: Gemini API)
- Storage: (Example: JSON file / SQLite)
- How to run: `uv run streamlit run app.py`
