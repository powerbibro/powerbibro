# Brand

Visual identity for everything the youtube-video skill produces, starting with the animated title intro (step 5 of SKILL.md). Use these values exactly; do not substitute near matches.

| Token      | Value                |
|------------|----------------------|
| Background | #0F1B2D              |
| Accent     | #D97757              |
| Text       | #FFFFFF              |
| Font       | Inter Bold (weight 700) |

## Usage notes

- Background fills the whole stage.
- Accent is the only non-neutral color: use it for emphasized words and graphic elements such as an underline bar.
- Text is white for everything that is not accent.
- Font: set `font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif; font-weight: 700;`. Do not load Inter from an external host, so the file stays self-contained. Inter renders where it is installed, and the fallback stack covers everywhere else.
