# Changelog

All notable changes to this skill are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this skill follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-08-08

### Added
- Initial release. Cleans raw dictation and meeting transcripts into readable paragraph form while preserving the speaker's wording, order, and meaning. Removes fillers, merges fragmented speaker blocks, and repairs transcription errors — classifying each edit as mechanical, a confident lexical repair, or an uncertain repair. Uncertain repairs (proper nouns, ambiguous words, meaning-affecting corrections) are made as best guesses and flagged in the chat response for user review, never silently. Supports inline, file, and artifact delivery.

---

[1.0.0]: https://github.com/WeMakeGood/cleaning-transcripts/releases/tag/v1.0.0
