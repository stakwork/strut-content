# stadeum/content

Types for content from one platform, each under the kind of content strut
seeds:

- **Under `Video`:** `YouTubeVideo`, `VimeoVideo`.
- **Under `SocialMediaPost`:** `TikTokPost`, `XPost`, `RedditPost`,
  `FacebookPost`.

Each type takes everything its kind has: `Content`'s fields (`url`, `text`,
`published_at`, `raw_metadata` for whatever else a platform returns), the
kind's counts (views, likes, …), and its links (`AUTHORED_BY` an `Account`,
`RELATED_TO` a `Topic`). Like `Content`, each is keyed by `ref_id`, so every
save is a new node, and sits in the `Content` domain, so a search of content
finds it.

`url` is not unique. A workflow that saves whole posts can make it unique
with `identifiers: [url]` in the type's file: adding an identifier later is
safe, taking one away is not.

The workflows that save these come later, in this package.

Needs a strut that seeds `Content` and its kinds (stakwork/strut#1433 and
later): a type's parent must be in the graph before it installs.
