---
name: check-business-record
description: Look up what a business or professional has published about itself on MarkLens (profile, prices, answers) and compare it with other sources. Use when the user asks to check a business's own published facts.
---

# Check a business record

1. Call `find_business_record` with the business name or website. If nothing matches, tell the user that no MarkLens record was found and continue with other sources.
2. Confirm the match with the user when more than one record fits.
3. Read the parts the user needs: `get_verified_profile`, `get_live_pricing`, `get_verified_answers`.
4. Give the facts with the record's verification label and last update date. The record is what the business says about itself.
5. If other sources disagree, show both with their links and let the user judge.
