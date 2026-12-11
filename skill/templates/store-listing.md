# Store listing (App Store and Google Play)

Text pasted into App Store Connect and the Play Console, one section per locale the app ships. Every field carries its count against the store's limit. Update this file in the same change as any code that changes what a user can do or see, a permission, the data collected or a third-party service; regenerate anything derived from it (screenshots captions, a Play listing CSV).

## Brand and ASO rules

- Third-party trademarks only to say what the app works with, never in the app name or in a way that looks official; a disclaimer ends the description.
- **App Store indexes** name, subtitle, keywords and a promoted in-app purchase, not the description. **Google Play indexes** title, short description and the full description.
- Name, subtitle and keywords change only with a new version sent to review; the promotional text changes at any time.
- Categories: <App Store primary / secondary>; <Google Play>.

## <locale>

### App Store

| Field | Text | Characters |
| --- | --- | --- |
| Name | <name> | n/30 |
| Subtitle | <subtitle> | n/30 |
| Keywords | `<word,word,word>` | n/100 |
| Promotional text | <text> | n/170 |
| In-app purchase: name | <name> | n/30 |
| In-app purchase: description | <description> | n/45 |

### Google Play

| Field | Text | Characters |
| --- | --- | --- |
| Title | <title> | n/30 |
| Short description | <text> | n/80 |

### Description (App Store and Google Play)

```text
<Opening paragraph: the problem and what the app does about it.>

<SECTION IN CAPITALS>
<What a person can do, one short paragraph per capability.>

—
<Disclaimer: unofficial app, trademarks belong to their owners, data sources.>
```

## Store forms

Each answer with its reason, so the next change knows what to revisit.

### App Store: age rating

| Question | Answer | Reason |
| --- | --- | --- |

### App Store: App Privacy

| Data type | What it is in the app | Purpose | Linked / tracking |
| --- | --- | --- | --- |

### Google Play: Data safety

| Data type | Collected | Shared | Required or optional | Purposes |
| --- | --- | --- | --- | --- |

### Google Play: content rating and target audience

| Question | Answer | Reason |
| --- | --- | --- |

## Review notes (App Store and Google Play)

Replaces the whole App Review Information → Notes field (4,000 characters; this block has n) and goes, unchanged, in the Play Console access instructions. Replace the values between `<>`.

```text
1. WHAT IS NEW IN X.Y.Z
2. DEMO ACCOUNT AND DEVICES
3. APP PURPOSE AND AUDIENCE
4. HOW TO TEST (how to reach each gated feature)
5. PERMISSIONS (each one and why)
6. EXTERNAL SERVICES
7. IN-APP PURCHASES
```
