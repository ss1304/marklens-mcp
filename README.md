# MarkLens: business records

MarkLens holds the records that businesses and professionals publish about themselves: who they are, what they offer, their prices and their answers to common questions. This plugin lets Claude look up those records and quote them with their verification label and date.

Everything is read only. No sign-in is needed.

The set of published records is small and growing. When a business has not published one, the search says so.

## What it includes

One connector to the MarkLens server at marklens.ai, with four read-only tools:

| Tool | What it returns |
|---|---|
| Find business record | Up to 5 records matching a name or website, each with a verification label |
| Get verified profile | Role, location, summary, qualifications, specialties and links, as published |
| Get live pricing | Published prices, or a plain note that none are published |
| Get verified answers | Published questions and answers |

One skill, Check a business record, which looks up what a business has published about itself and compares it with other sources.

## What the labels mean

- **Domain verified:** email confirmed at the record's own domain.
- **Ownership confirmed by MarkLens:** checked by the team another way, with the method and date.
- **Self-published:** identity not checked.

A label is about who published the record. It does not mean MarkLens checked every claim in it.

## Try asking

- "Find the MarkLens record for marklens.ai."
- "What prices does MarkLens publish on its record?"
- "What does the MarkLens record say about refunds?"

## Data and privacy

The plugin contacts only the MarkLens server. The server receives the name, website or question that Claude sends to a tool. MarkLens logs which tool was called, which assistant called it, the time, how long it took and a one-way hash of the caller's IP address. It does not log the question text. Logs are kept until deletion is requested.

[Privacy policy](https://marklens.ai/privacy)

## Support

Email hello@marklens.ai or use the [contact page](https://marklens.ai/contact). Operated by Purusartha Works Private Limited.
