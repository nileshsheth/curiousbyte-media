# Video library

Store each Short in its own numbered folder. Use descriptive slugs once the topics are known.

```
videos/
├── 001-topic-slug/
│   ├── final.mp4
│   ├── script.md
│   └── metadata.md
├── 002-topic-slug/
│   ├── final.mp4
│   ├── script.md
│   └── metadata.md
└── 003-topic-slug/
    ├── final.mp4
    ├── script.md
    └── metadata.md
```

The three numbered folders are prepared as placeholders. Replace `topic-slug` with a short lowercase topic name when ready.

## File guidance
- `final.mp4`: exported final video (upload separately; see note below).
- `script.md`: narration and on-screen text.
- `metadata.md`: title, description, hashtags, thumbnail notes, publishing URL and metrics.

Do not commit drafts, source footage or large intermediate exports unless they are genuinely useful. Keep private data and account details out of recordings.

## Large video files
GitHub's browser upload limit is 25 MiB per file. For larger videos, use Git LFS or store the video in an appropriate external drive and add a private/shared link in `metadata.md`. Keep this repository's visibility in mind before uploading unpublished content.