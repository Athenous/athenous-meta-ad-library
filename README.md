# Athenous for Meta Ad Library

Study competitors' Facebook and Instagram ads that you paste or save from the Meta Ad Library: competitor read, offers and angles map, what changed, and an original creative brief. Paste your ads and get a short answer first, then the evidence behind it. No account is needed.

Athenous is independent of Meta. Meta does not make, sponsor or endorse this plugin.

## What you can ask

- "Here are 20 ads from a competitor. What are they doing?"
- "Compare the offers of these three brands."
- "What changed since the list I saved last month?"
- "Give me three original ad ideas for my brand from this."

## Skills

| Skill | What you get |
| --- | --- |
| `meta-ad-library-competitor-read` | One brand's main ideas, offers and formats, with the age of each ad |
| `meta-ad-library-angle-map` | What each brand says, and where you can stand out |
| `meta-ad-library-what-changed` | Ads kept, started and stopped between two dates |
| `meta-ad-library-creative-brief` | Three original ideas with opening lines and a test |

## What you need

Ads copied from the public Meta Ad Library: text, start date, Library ID, format and link, or screenshots. Each skill lists the columns it uses. Remove names, emails and phone numbers of people before you paste a file.

The skills read and write text. They do not change your ads, budgets or website.

## Install

In Claude, open Plugins and search for "Athenous". In Claude Code:

```
/plugin marketplace add Athenous/athenous-meta-ad-library
/plugin install athenous-meta-ad-library@athenous-meta-ad-library
```

## Connect Athenous (optional)

The plugin includes the hosted Athenous connector at `https://mcp.athenous.io/mcp`. It stays off until you sign in and choose one workspace. There is no API key to paste.

- **Reads:** with it, a skill can read ads you saved earlier with the Athenous Spy browser extension, and one public landing page at a time. This needs an API, Pro, Agency or Enterprise plan.
- **Does not give:** live search of the library, spend, clicks, sales, targeting.
- **Other tools:** all Athenous plugins share one connector, so it has more tools than this plugin uses. After you approve a preview, some can save drafts, notes and research. On API, Agency and Enterprise plans, one can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign in Athenous. No skill in this plugin saves or publishes anything.

Without a connection, the plugin sends nothing to Athenous. It has no scripts and no tracking.

## Links

- [Athenous](https://athenous.io/skills/?utm_source=github&utm_medium=repository&utm_campaign=athenous-meta-ad-library)
- [Connector documentation](https://developers.athenous.io/mcp)
- [Privacy policy](https://athenous.io/privacy-policy/)
- [Support](https://athenous.io/contact/)

## License

The text of this plugin is licensed under [CC BY 4.0](LICENSE). You may use and adapt it, also for paid work, if you credit Athenous. The license does not cover the Athenous name and icon. Other product names belong to their owners.
