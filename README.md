# Markdown to Google Docs Converter

This project converts markdown meeting notes into a well-formatted Google Doc using the Google Docs API.  
It is designed to run in Google Colab and demonstrates programmatic document creation, structured formatting, and API integration.

---

## Features

- Programmatically creates a new Google Doc
- Converts markdown headings:
  - `#` → Heading 1
  - `##` → Heading 2
  - `###` → Heading 3
- Maintains nested bullet point hierarchy with indentation
- Converts markdown checkboxes (`- [ ]`) into Google Docs checkboxes
- Styles `@mentions` with bold text and color
- Preserves footer information with distinct styling
- Includes basic error handling and clean code structure

---

## Tech Stack

- Python 3
- Google Docs API
- Google Colab Authentication
- `google-api-python-client`
- `google-auth`

---

## Repository Structure

```
.
├── README.md
├── notebooks/
│   └── markdown_to_google_doc.ipynb
├── src/
│   └── converter.py
├── example/
│   └── meeting_notes.md
```

---

## Setup Instructions (Google Colab)

1. Open the notebook:
   ```
   notebooks/markdown_to_google_doc.ipynb
   ```

2. Install required dependencies:
   ```python
   !pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib
   ```

3. Authenticate with Google:
   ```python
   from google.colab import auth
   auth.authenticate_user()
   ```

---

## How It Works

1. Markdown content is parsed into structured blocks (headings, bullets, checkboxes, footer).
2. The entire document text is inserted into Google Docs in a single operation.
3. Formatting is applied using `batchUpdate`:
   - Paragraph styles for headings
   - Bullet presets for lists and checkboxes
   - Indentation for nested items
   - Text styling for mentions and footer content
4. A new Google Doc is created and populated automatically.

---

## Running the Converter

### In Google Colab

```python
doc_id = markdown_to_google_doc(MARKDOWN_TEXT, doc_title="Product Team Sync")
print(f"https://docs.google.com/document/d/{doc_id}/edit")
```

### As a Script

```bash
python src/converter.py --md_path example/meeting_notes.md --title "Product Team Sync"
```

---

## Error Handling

- Handles Google authentication and API errors gracefully
- Provides clear runtime errors for invalid requests or API failures
- Uses stable index handling to avoid Google Docs range issues

---

## Notes

- Uses Application Default Credentials in Google Colab
- Requires Google Docs API scope:
  ```
  https://www.googleapis.com/auth/documents
  ```

---

## Author

**Kushaan Kaushik**  
GitHub: https://github.com/kuxhaan7
