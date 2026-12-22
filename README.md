# Amigo Crew model list

The list Amigo Crew reads to know each provider's current AI models and agent program versions.

- `feed.json` is `{"payload": base64, "signature": base64}`: the list and an Ed25519 signature over its exact bytes.
- The app refuses a list that is not signed with a key built into it, and one older than the list it already has.
- The file is written by an automatic check. Changes made here by hand are refused by the app.
