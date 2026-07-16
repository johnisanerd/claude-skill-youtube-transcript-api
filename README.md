# claude-skill-youtube-transcript-api

A [Claude and agent skill](https://agentskills.io/specification) that fetches YouTube transcripts as structured JSON, SRT, or VTT, powered by the [YouTube Transcript and Subtitles Scraper API](https://apify.com/johnvc/YoutubeTranscripts?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it one YouTube URL or a batch array and it returns one row per video: the full transcript text, timestamped snippets, language details, and the video's title, channel, and view count. Handles Shorts, language preference, translation, and SRT or VTT output, and it runs from cloud IPs without IpBlocked errors.

## Install

```bash
npx skills add johnisanerd/claude-skill-youtube-transcript-api
```

The skill lives in the `apify-youtube-transcript-api/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [YouTube Transcript and Subtitles Scraper API](https://apify.com/johnvc/YoutubeTranscripts?fpr=9n7kx3&fp_sid=skillrepo) (pay per video, MCP-ready)
- Companion skill: [claude-skill-youtube-transcripts-llm-training-data](https://github.com/johnisanerd/claude-skill-youtube-transcripts-llm-training-data)
