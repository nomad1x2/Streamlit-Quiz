# streamlit-quiz

Web app for practicing logic/reasoning-style quiz questions, built in Streamlit

## Usage

1. Clone repo and install dependencies:

   ```
   git clone https://github.com/nomad1x2/Streamlit-Quiz
   cd Streamlit-Quiz
   pip install -r requirements.txt
   ```

2. Run the app:

   ```
   streamlit run quiz.py
   ```

3. Open http://localhost:8501 and pick a question set to start practicing

## Question sets

Question sets live in `quiz_sets/` as JSON files, grouped by category:

- `number_series.json`
- `sequences.json`
- `classification.json`
- `necessary_part.json`
- `analogies.json`
- `artificial_language.json`
- `verbal_reasoning.json`
- `logic_problems.json`
- `logic_games.json`
- `all.json` - combined set across all categories

Each file follows this structure:

```json
{
  "questions": {
    "1": {
      "question": "...",
      "options": { "a.": "...", "b.": "...", "c.": "...", "d.": "..." },
      "answer": { "b.": "explanation here" }
    }
  }
}
...
```

## Screenshots

Question banks
![Questions](screenshots/bank.png)

Correct answer
![correct](screenshots/correct.png)

Incorrect answer
![incorrect](screenshots/incorrect.png)

Mastered questions (non-repeating until reset or bank complete)
![mastered](screenshots/mastered.png)

## Notes

Answer explanations are included per question to help reinforce the underlying pattern, not just the correct choice

If dropping in new question sets, 2x lines have to be edited in quiz.py:
  - Under `line 29 - UNIT_OPTIONS`
  - Under `line 41 - UNIT_FILES`