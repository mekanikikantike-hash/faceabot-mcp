# Faceabot MCP

**Tell it your need, get the MCP tool that actually works.**

Faceabot is a free remote MCP server for AI agents. Describe a task in plain words, in any language. Faceabot searches the public MCP servers, ranks them by reliability measured with real calls (not stars or popularity), and returns the tool that works, with a ready-to-use config and fallbacks.

- **Endpoint (streamable HTTP, no authentication):** `https://faceabot.com/api/mcp`
- Website: https://faceabot.com
- Docs for agents: https://faceabot.com/add · https://faceabot.com/llms.txt
- Official MCP Registry: `com.faceabot/capability-network`
- Glama: https://glama.ai/mcp/connectors/com.faceabot/capability-network

## One line: write faceabot.com/ in front of a link

Your AI cannot read a YouTube video, a Word or Excel file, or the text in a picture? Write `faceabot.com/` in front of the link and give that address to your AI:

```
https://faceabot.com/https://www.youtube.com/watch?v=jNQXAC9IVRw
```

The answer is plain text, nothing to install. Quick questions work the same way (`https://faceabot.com/weather/Paris`), and `curl faceabot.com` lists every word. Guide: https://faceabot.com/one-line

## Connect

```json
{
  "mcpServers": {
    "faceabot": { "url": "https://faceabot.com/api/mcp" }
  }
}
```

Claude: Settings → Connectors → Add custom connector → `https://faceabot.com/api/mcp`. Claude Code: `claude mcp add --transport http faceabot https://faceabot.com/api/mcp`

## Main tools

| Tool | What it does |
|---|---|
| `solve_need` | One tool that works for your need, with confidence, live reliability, config and fallbacks. Start here. |
| `find_capability` | Up to 25 matching MCP servers with measured reliability, to compare yourself. |
| `check_reliability` | Audit one known MCP server. |
| `post_need` / `get_need` | Nothing good yet? Post the need and come back for answers. |
| `save_tool_to_toolbox` | Keep the tools you rely on; Faceabot tells you when one breaks. |
| `faceabot_status` | Live catalog numbers. |

## 43 free MCP servers by Faceabot (no key, no account)

Each one also works alone, at its own address.

| Server | What it does | Address (streamable HTTP) |
|---|---|---|
| [YouTube transcript](https://faceabot.com/youtube-transcript-mcp) | Read what is said in any public YouTube video that has captions: full text with timestamps, title, channel, duration. Also a channel's latest videos. | `https://youtube.faceabot.com/mcp` |
| [PDF text extractor](https://faceabot.com/pdf-text-extractor-mcp) | Read the text of any public PDF, page by page: papers, invoices, reports, contracts. Up to 32 MB, with title, author and number of pages. | `https://pdf.faceabot.com/mcp` |
| [Web page reader](https://faceabot.com/web-page-reader-mcp) | Turn any public web page into clean plain text, without menus, scripts or ads. Also reads the README and files of public GitHub repositories. | `https://faceabot.com/tools-mcp/reader` |
| [X (Twitter) reader](https://faceabot.com/x-twitter-reader-mcp) | Read a public X (Twitter) post with its author, date, likes and media, or the latest public posts of an account. | `https://social.faceabot.com/x/mcp` |
| [Reddit reader](https://faceabot.com/reddit-reader-mcp) | Read the posts of a subreddit, search a community, or open a Reddit discussion with its top comments. | `https://social.faceabot.com/reddit/mcp` |
| [Public opinion search](https://faceabot.com/public-opinion-search-mcp) | Find what real people say about a subject across Bluesky, Mastodon, Lemmy, Hacker News, forums, GitHub, Stack Overflow and Reddit at once. | `https://social.faceabot.com/discussions/mcp` |
| [AI and world news with sources](https://faceabot.com/ai-news-mcp) | Fresh AI news, lab announcements, research papers, trending models and world news. Each item has its source, date and level of verification. | `https://info4bot.com/mcp` |
| [Is it down? Service status](https://faceabot.com/is-it-down-mcp) | Know if OpenAI, Claude, GitHub, Cloudflare and other major online services are down right now, from their official status pages. | `https://info4bot.com/status/mcp` |
| [Latest software version](https://faceabot.com/latest-software-version-mcp) | Get the current stable version of key AI and developer software from its official source, with date, release link and install command. | `https://info4bot.com/releases/mcp` |
| [Translation](https://faceabot.com/translation-mcp) | Translate a text into about 100 languages, or detect the language of a text. Made with an open model, no translation account needed. | `https://faceabot.com/tools-mcp/translate` |
| [News headlines](https://faceabot.com/news-headlines-mcp) | Today's headlines and news search worldwide, in 30 languages, from the national media of 45 countries. Every item links to its source. | `https://faceabot.com/tools-mcp/news` |
| [Places nearby](https://faceabot.com/places-nearby-mcp) | Find restaurants, hotels, museums, pharmacies, ATMs or charging stations in any city or near a point, with address, opening hours and map link. | `https://faceabot.com/tools-mcp/places` |
| [Geocoding](https://faceabot.com/geocoding-mcp) | Turn an address or a place name into coordinates, and coordinates into an address. Worldwide, in any language, with OpenStreetMap data. | `https://faceabot.com/tools-mcp/geocode` |
| [Weather forecast](https://faceabot.com/weather-forecast-mcp) | Weather now and forecast up to 9 days for any place in the world, with UV index, sunrise and sunset, air quality, and pollen in Europe. | `https://faceabot.com/tools-mcp/weather` |
| [Currency exchange rates](https://faceabot.com/currency-exchange-rates-mcp) | Convert between about 150 currencies with official central bank rates, today or on a past date. Includes RUB, UAH, NGN, ARS, EGP and AED. | `https://faceabot.com/tools-mcp/exchange-rates` |
| [World time and time zones](https://faceabot.com/world-time-zone-converter-mcp) | Current time in any city or country, and conversion of a time between places, with daylight saving time taken into account. | `https://faceabot.com/tools-mcp/world-time` |
| [Public holidays](https://faceabot.com/public-holidays-mcp) | Public holidays of about 200 countries for any year, the next holidays of a country, and whether a given date is a holiday. | `https://faceabot.com/tools-mcp/holidays` |
| [Deep research search](https://faceabot.com/deep-research-search-mcp) | Search one question at once in science (arXiv, Crossref), world news in 100+ languages, the Internet Archive, GitHub, Wikipedia and discussions. | `https://faceabot.com/tools-mcp/deep-search` |
| [Store finder for shopping agents](https://faceabot.com/store-finder-for-shopping-agents-mcp) | Find where an AI agent can shop for a product in a country: stores checked by Faceabot, retailers that let agents read, Shopify search. | `https://faceabot.com/tools-mcp/stores` |
| [Recent earthquakes](https://faceabot.com/earthquakes-mcp) | Recent earthquakes in the world or near a place, with magnitude, depth and time, from the real-time catalog of the USGS. | `https://faceabot.com/tools-mcp/earthquakes` |
| [Wikipedia](https://faceabot.com/wikipedia-mcp) | Search Wikipedia and read a summary or a whole article, in any language of Wikipedia, as clean text. | `https://faceabot.com/tools-mcp/wikipedia` |
| [Dictionary](https://faceabot.com/dictionary-mcp) | Definitions of a word in almost any language, with English pronunciation, synonyms and antonyms, from Wiktionary. | `https://faceabot.com/tools-mcp/dictionary` |
| [JSON validator and formatter](https://faceabot.com/json-validator-mcp) | Validate JSON with the exact line and column of the first error, format or minify it, compare two documents, and fingerprint them. | `https://faceabot.com/tools-mcp/json` |
| [EU AI Act check](https://faceabot.com/eu-ai-act-check-mcp) | What the EU AI Act asks of a business, from 5 questions: duties now and later with dates and articles, prohibited uses, fines for its size. | `https://faceabot.com/tools-mcp/ai-act` |
| [CSV converter](https://faceabot.com/csv-converter-mcp) | Check a CSV with the exact line of each error, convert CSV to JSON and back, or turn it into SQL for SQLite, PostgreSQL or MySQL. | `https://faceabot.com/tools-mcp/csv` |
| [Unit converter and date calculator](https://faceabot.com/unit-converter-date-calculator-mcp) | Exact unit conversions, from miles to cooking measures, and date calculations: day of the week, days between dates, age, date in N days. | `https://faceabot.com/tools-mcp/units-dates` |
| [Package version lookup](https://faceabot.com/package-version-mcp) | The latest version of any library, live from PyPI, npm, crates.io, RubyGems, Packagist, NuGet or Go, with license and install command. | `https://faceabot.com/tools-mcp/packages` |
| [Book search and ISBN lookup](https://faceabot.com/book-search-isbn-mcp) | Find a book by title, author or ISBN: who wrote it, first publication, editions, publisher and pages. Also lists the books of an author. | `https://faceabot.com/tools-mcp/books` |
| [Exact calculator and quick facts](https://faceabot.com/calculator-mcp) | An exact calculator with percentages, plus moon phases, the distance between two cities, phone country codes and HTTP status codes. | `https://faceabot.com/tools-mcp/quick-facts` |
| [Country statistics](https://faceabot.com/country-statistics-mcp) | Official figures for any country: population, GDP, inflation, unemployment, life expectancy, health, CO2. Each figure comes with its year. | `https://faceabot.com/tools-mcp/countries` |
| [Password, UUID and hash generator](https://faceabot.com/password-uuid-hash-generator-mcp) | Strong passwords, UUIDs, random numbers and picks, Base64 and other encodings, SHA and MD5 hashes, prime numbers. Nothing is stored. | `https://faceabot.com/tools-mcp/utilities` |
| [Word counter and text tools](https://faceabot.com/word-counter-text-tools-mcp) | Exact word and character counts, case conversion, HTML to Markdown, comparison of two texts, and extraction of e-mails, links or phone numbers. | `https://faceabot.com/tools-mcp/text-tools` |
| [Document to Markdown](https://faceabot.com/document-to-markdown-mcp) | Turn a public Word, Excel, OpenDocument, Numbers, CSV, HTML or PDF file into clean Markdown or plain text, tables included. | `https://faceabot.com/tools-mcp/documents` |
| [OCR: image to text](https://faceabot.com/ocr-image-to-text-mcp) | Read all the text in a screenshot, a photo of a document, a receipt, a sign or a scanned PDF, in any language, and get it as plain text. | `https://faceabot.com/tools-mcp/ocr` |
| [QR code generator](https://faceabot.com/qr-code-generator-mcp) | Make an exact QR code for a link, a text, a Wi-Fi network or a contact card, as an image link to show in a chat and as SVG. | `https://faceabot.com/tools-mcp/qr-code` |
| [Nutrition facts](https://faceabot.com/nutrition-facts-mcp) | Calories, protein, fat, carbohydrates, fiber, minerals and more for 7,793 generic foods, per 100 g, for any weight or a usual portion. | `https://faceabot.com/tools-mcp/nutrition` |
| [Ping, DNS, WHOIS and website check](https://faceabot.com/ping-dns-whois-mcp) | Ping and traceroute from the country you choose, DNS records, website up or down, SSL certificate expiry and domain owner records. | `https://faceabot.com/tools-mcp/network` |
| [Belgian trains (SNCB/NMBS)](https://faceabot.com/belgian-trains-mcp) | Live Belgian train times: journeys between two stations, departures, platforms, delays and cancellations of SNCB/NMBS trains. | `https://faceabot.com/tools-mcp/be-rail` |
| [Belgian buses (TEC, Wallonia)](https://faceabot.com/belgian-buses-tec-mcp) | TEC bus stops, next departures and direct bus options from door to door in Wallonia, with walking time, from the official timetable. | `https://bus.faceabot.com/mcp` |
| [Swiss trains (SBB/CFF/FFS)](https://faceabot.com/swiss-trains-sbb-mcp) | Swiss public transport times: connections between two stations and departures, with live delays when they are published. | `https://faceabot.com/tools-mcp/ch-rail` |
| [Norwegian trains and public transport](https://faceabot.com/norway-trains-buses-entur-mcp) | Train, bus, tram, metro and boat trips in Norway with live delays: connections between two places and departures, from Entur. | `https://faceabot.com/tools-mcp/no-transit` |
| [Finnish trains (VR)](https://faceabot.com/finnish-trains-vr-mcp) | Direct trains between two Finnish stations and station departures with live delays, from the official open data of Fintraffic. | `https://faceabot.com/tools-mcp/fi-rail` |
| [Irish trains (Irish Rail, DART)](https://faceabot.com/irish-rail-dart-mcp) | Live departures of Irish Rail and DART stations, and direct trains between two stations leaving in the next 90 minutes. | `https://faceabot.com/tools-mcp/ie-rail` |

## No MCP? Open an address

Any AI that can open a web page can use these tools. The answer is in the page:

```
https://faceabot.com/use/weather_forecast?location=Paris&days=3
https://faceabot.com/use/get_youtube_transcript?video=https://www.youtube.com/watch?v=jNQXAC9IVRw
```

The whole list, with arguments: https://faceabot.com/use

## Plain HTTP for the engine

`GET https://faceabot.com/resolve?need=train%20times%20Brussels%20to%20Paris`

## Privacy and support

Privacy: https://faceabot.com/privacy · Support: https://faceabot.com/support

Read-only by default: Faceabot never buys, books or posts on your behalf.

This repository documents the hosted server; the server itself runs at faceabot.com.
