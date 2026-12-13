# SharePDF

SharePDF turns PDF, Word and PowerPoint files into share links and shows who opened them, for how long, and which pages they read.

- To share a file at a public URL, call `share_document` with `source_url`. For a local file, call `start_upload`, PUT the file to the returned URL, then call `share_document` with the `upload_key`.
- To make a new document, such as an invoice, quote or proposal, call `create_document` with `html` or `markdown`, then call `get_document` until its `status` is `ready`. `get_account` returns the user's saved business details for the sender.
- Give the user the `share_url` from the result. That is the link to send.
- To gate a document behind an email form, pass `require_email: true`. Captured emails appear in `list_leads`.
- To see who read a document, call `get_analytics` with its `document_id`. View counts update within about 15 minutes.
- Document ids are short strings such as `k7Qm2xPa`. Find them with `list_documents`.
- Deleting documents is only possible in the SharePDF dashboard, not here.
