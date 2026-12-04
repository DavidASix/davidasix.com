# YouTube Payoff — Implementation Plan

## Overview

A new tool called **YouTube Payoff** that summarizes YouTube videos and analyzes the "payoff" of clickbait titles and thumbnails. Users paste a YouTube URL, the server fetches video metadata and transcript, sends them to OpenAI for analysis, and returns a structured summary with clickbait payoff breakdown.

---

## Features

- Paste a YouTube URL and get an instant breakdown
- Video metadata (title, author, thumbnail) fetched via YouTube oEmbed
- Transcript fetched via `youtube-transcript` npm package (auto-generated captions as fallback)
- OpenAI `gpt-5.4-mini` produces a concise summary, clickbait payoff analysis, and structural breakdown
- Results displayed below the search input
- Transcript word count capped at 5,000 words (~30 min video) to control costs and context window usage
- Ephemeral results only — no server-side caching or persistence

---

## API Design

### tRPC Router: `youtubePayoff`

**Procedure: `analyze`**

- **Type:** `publicProcedure.mutation()`
- **Input:**
  ```ts
  z.object({
    url: z.string().url(),
  })
  ```
- **Output:**
  ```ts
  z.object({
    title: z.string(),
    author: z.string(),
    link: z.string(),
    thumbnail_url: z.string(),
    short_summary: z.string(),
    payoff: z.string(),
    structure: z.string(),
    transcript_unavailable: z.boolean().optional(),
  })
  ```

### Processing Pipeline

1. **Validate & extract video ID** from the YouTube URL
   - Support formats: `youtube.com/watch?v=`, `youtu.be/`, `youtube.com/shorts/`, `youtube.com/embed/`
   - Reject URLs that don't resolve to a valid video ID
2. **Fetch oEmbed data** from `https://www.youtube.com/oembed?url=<encoded_url>&format=json`
   - Extract `title`, `author_name`, `thumbnail_url`
   - If oEmbed fails, return an error (video is private, unavailable, or not a valid URL)
3. **Check transcript word count** — if over 5,000 words, reject with a clear error message
4. **Fetch transcript** using `youtube-transcript`
   - Try manual captions first, fall back to auto-generated
   - If neither is available, set `transcript_unavailable: true` and return partial data (title, author, thumbnail) with empty summary fields and a user-facing message
5. **Send to OpenAI** using `gpt-5.4-mini` with structured output
   - System prompt instructs the model to return JSON with `short_summary`, `payoff`, and `structure`
   - Use OpenAI's JSON mode or structured outputs to guarantee valid response shape
6. **Return** the combined response

### OpenAI Prompt

```
You are a concise video analyst. Given a YouTube video title and transcript, produce a JSON object with exactly these fields:

- "short_summary": A 2-3 sentence plain-text summary of the video content.
- "payoff": A markdown-formatted analysis of whether the video's title and thumbnail deliver on their promise. Explain what clickbait elements exist (if any) and whether the content justifies them.
- "structure": A markdown-formatted breakdown of the video's key points. If the video lists steps, bullet points, or numbered items, reproduce them concisely.

Video title: <title>
Video transcript: <transcript>
```

---

## New Files

```
src/
├── app/tools/youtube-payoff/
│   ├── _metadata.ts                              # ToolMeta export
│   ├── page.tsx                                  # Client component with URL input + results
│   └── _components/
│       ├── url-input.tsx                         # URL input form section
│       └── analysis-results.tsx                  # Results display section
├── server/api/routers/
│   └── youtube-payoff.ts                         # tRPC router with analyze procedure
```

## Modified Files

| File | Change |
|---|---|
| `src/app/tools/tool-directory.ts` | Import and register youtube-payoff metadata |
| `src/server/api/root.ts` | Import and register youtubePayoff router |
| `package.json` | Add `youtube-transcript` and `openai` dependencies |
| `src/env.js` | Add `OPENAI_API_KEY` server env var with Zod validation |

---

## Page Design

### Layout

The page follows the existing tool conventions (`"use client"`, `font-jersey-10` heading, `cn()` for classes) but uses a single-column layout instead of the two-column grid (since there's only one input — the URL).

### States

1. **Idle** — URL input with a submit button. Heading + description from metadata rendered above.
2. **Loading** — Input disabled, submit button shows spinner, skeleton placeholders for result sections.
3. **Error** — Inline error message below the input (invalid URL, no transcript, transcript too long, etc.).
4. **Partial** — Video metadata (title, author, thumbnail) shown with a notice that the transcript could not be fetched.
5. **Success** — Full results displayed below the input:
   - Video header: thumbnail, title (linked to YouTube), author
   - Short Summary: plain text in a card
   - Payoff: markdown-rendered analysis in a card
   - Structure: markdown-rendered breakdown in a card

### URL Input Section (`url-input.tsx`)

- Text input for the YouTube URL
- Submit button (disabled when input is empty or a request is in-flight)
- Error message display area

### Results Section (`analysis-results.tsx`)

- Video info card with thumbnail, title, and author
- Three content cards for `short_summary`, `payoff`, and `structure`
- Markdown rendering via `react-markdown` + `remark-gfm` (already used in the project)

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | Yes | API key for OpenAI gpt-5.4-mini |

Added to `src/env.js` as a server-only variable with `z.string().min(1)` validation.

---

## Error Handling

| Scenario | Behavior |
|---|---|
| Invalid YouTube URL | Return tRPC error with message "Please enter a valid YouTube URL" |
| oEmbed fetch fails | Return tRPC error: "Video not found or unavailable" |
| Transcript over 5,000 words | Return tRPC error: "Transcript is too long. Maximum is 5,000 words (~30 minute video)." |
| No transcript available | Return partial data with `transcript_unavailable: true`, empty summary fields |
| OpenAI API error | Return tRPC error: "Failed to analyze video. Please try again." |
| OpenAI returns invalid JSON | Return tRPC error: "Failed to analyze video. Please try again." |

---

## Dependencies

| Package | Purpose |
|---|---|
| `youtube-transcript` | Fetch YouTube video transcripts (manual + auto-generated) |
| `openai` | Official OpenAI Node.js SDK for gpt-5.4-mini |

---

## Out of Scope

- Rate limiting / usage restrictions (coming later per user)
- Server-side caching or database persistence
- Authentication / user accounts
- History of analyzed videos
