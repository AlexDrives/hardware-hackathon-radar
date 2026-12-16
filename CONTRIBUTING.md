# Public Contribution Guide

Thanks for helping maintain the Hardware Hackathon Radar.

## Add or update an event

1. Edit [`data/hackathons.json`](data/hackathons.json) using the required fields documented in [`AGENTS.md`](AGENTS.md).
2. Update the current-opportunities table in [`README.md`](README.md) when an event has an active or upcoming window.
3. Run the data validator.

```bash
python scripts/validate_data.py
```

You can also open an [event submission issue](../../issues/new?template=add-hackathon.yml) or a [status update issue](../../issues/new?template=update-status.yml).

## Source and status rules

- Prefer official event pages, registration forms, rules, and organizer announcements.
- Link the source for dates, eligibility, hardware, and prizes.
- Distinguish registration, event, submission, and hardware-request deadlines.
- Use `unverified` when official pages do not settle an important detail.
- Update `last_verified` only for facts checked during that review.

## Public-data and privacy rules

This repository is public. Add public event facts and publicly released third-party project references only. Do not add unpublished team concepts, private application drafts, personal information, private repository links, credentials, or non-public sponsor details. Keep project design documents in their intended private workspace.

## AI-agent handoff

Agents may propose changes to the dataset and README after checking the current date and official sources. Review the diff for private or unpublished material before publishing. Do not infer that an event accepts international applicants when its rules do not say so.
