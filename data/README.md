# data/docs-extra.json

Research for each document goes here, keyed by the document id (`caste`, `license`, `ration-add` ...).
No code change is needed: the Journey page reads this file when it loads. If a document has no entry, it keeps showing the short built-in text.
All text is simple Gujarati. Use `null` when a fact is not found. Never guess fees, days or phone numbers.

```json
{
  "license": {
    "intro": "2-3 line: what this paper is and who needs it",
    "paper_notes": [ { "what": "what this paper is", "where": "where to get it", "tip": "common mistake" } ],
    "papers_more": [ { "name": "extra paper", "optional": false, "what": "", "where": "", "tip": "" } ],
    "step_notes": [ { "detail": "", "who": "", "where": "", "days": "", "fee_rs": null, "tip": "" } ],
    "steps_full": [ { "title": "step", "detail": "", "who": "", "where": "", "days": "", "fee_rs": null, "tip": "" } ],
    "ver": 1,
    "total_days": { "min": null, "max": null },
    "total_fee_rs": null,
    "reject": ["reason the application is rejected"],
    "mistakes": ["common mistake"],
    "problems": [ { "problem": "", "solution": "" } ],
    "faq": [ ["question", "answer"] ],
    "after": "what to do after approval",
    "validity": "how long it is valid",
    "sources": [ { "title": "", "url": "", "type": "official|ground|news", "date": "YYYY-MM-DD" } ]
  }
}
```

Rules
- `paper_notes[i]` and `step_notes[i]` match the existing `papers[i]` and `steps[i]` of that document by position. Keep the order; add new papers only in `papers_more`.
- `steps_full` replaces the built-in steps (use it when the real process is longer). Bump `ver` whenever its list changes; this clears old step ticks so progress does not shift.
- Every entry needs `sources`. Anything without an official source goes into `mistakes`/`problems` only if marked `type: ground`.
