---
name: social-media
description: "Get public social media data - Threads posts and profiles, TikTok profiles and videos, Pinterest boards and pins, YouTube videos and comments, through Aurelix Actors on Apify (Pinterest Scraper, Threads Profile Scraper, Threads Scraper, TikTok Follower Count Scraper, YouTube Comments Scraper, YouTube Video Scraper). Use when the user asks for posts, profile stats, follower counts, videos or comments from Threads, TikTok, Pinterest or YouTube, as CSV or JSON."
license: MIT
metadata:
  author: Aurelix
  apify-actors: aurelix/pinterest-scraper aurelix/threads-profile-scraper aurelix/threads-scraper aurelix/tiktok-profile-scraper aurelix/youtube-comments-scraper aurelix/youtube-video-scraper
---

# Social media

Threads, TikTok, Pinterest and YouTube posts, profiles, videos and comments, one Aurelix Actor per source. Each returns one row per result from public pages a logged-out visitor can see; no login is used.

## Example prompts

- "How many followers, pins and boards does the Pinterest profile marthastewart have, and what did it pin last?"
- "Get the follower counts and bio links of @nasa, @natgeo and @notionhq on Threads and sort them by followers"
- "Find the top Threads posts about 'electric cars' and summarise what people like and dislike"
- "Get the follower counts and the last 5 videos' views for @nasa and @natgeo on TikTok and compare their engagement"
- "Get the 500 newest comments on this YouTube video and summarise what viewers ask for most"

## Pick the Actor

| Actor | What it returns | Main input | Price |
|---|---|---|---|
| `aurelix/pinterest-scraper` | Exports Pinterest profiles (follower count), boards and pin links with saves and links, keyword search for discovery | `searchTerms`, `maxPinsPerInput`, `incremental` | $0.0009 per pin |
| `aurelix/threads-profile-scraper` | Public Threads profiles by @username: user ID, follower count, bio, bio links, verified badge, picture and recent posts | `profiles`, `maxPostsPerProfile`, `incremental` | $0.0008 per profile |
| `aurelix/threads-scraper` | Returns public Threads posts from keyword and #hashtag searches, @profiles and post links, with engagement counts and media | `searchTerms`, `profiles`, `posts` | $0.0008 per post |
| `aurelix/tiktok-profile-scraper` | Returns TikTok profile stats (followers, likes, bio, verified) and the newest videos' views, likes, comments, shares and saves | `profiles`, `maxVideosPerProfile`, `incremental` | $0.0008 per video |
| `aurelix/youtube-comments-scraper` | Returns public YouTube comments and replies from video links and channels, with likes, authors, pinned and hearted flags and publish times | `videos`, `channels`, `maxVideosPerChannel` | $0.0004 per comment |
| `aurelix/youtube-video-scraper` | Full details for every YouTube video in a search, channel or playlist: views, likes, comments, tags, publish time | `searchTerms`, `maxResults`, `uploadDate` | $0.00025 per video |

## How to call it

Read the live input schema and price first, then run, then read the dataset.

**Apify MCP server** (`https://mcp.apify.com`):

1. `fetch-actor-details` with `actor: "aurelix/pinterest-scraper"` (input schema and live price)
2. `call-actor` with `actor: "aurelix/pinterest-scraper"` and the input
3. `get-dataset-items` with the run's `datasetId`; a long run can outlast the call wait, so poll it with `get-actor-run`

**Apify CLI** (`apify login` or `APIFY_TOKEN` set):

```bash
apify actors info aurelix/pinterest-scraper --input --json 2>/dev/null
apify actors call aurelix/pinterest-scraper --input-file input.json --json 2>/dev/null
apify datasets get-items DATASET_ID --format json 2>/dev/null
```

## Input

**`aurelix/pinterest-scraper`**: `searchTerms` (string[]): Search terms; `maxPinsPerInput` (integer): Max pins per input; `incremental` (boolean): Only new pins since last run; `boardUrls` (string[]): Board links; `profileUrls` (string[]): Profile links or usernames; `pinUrls` (string[]): Pin links or IDs.

```json
{"searchTerms": ["garden ideas"], "maxPinsPerInput": 20}
```

**`aurelix/threads-profile-scraper`**: `profiles` (string[]): Profiles; `maxPostsPerProfile` (integer): Recent posts per profile; `incremental` (boolean): Skip posts already returned.

```json
{"profiles": ["@nasa", "@notionhq"], "maxPostsPerProfile": 3}
```

**`aurelix/threads-scraper`**: `searchTerms` (string[]): Search terms and #hashtags; `profiles` (string[]): Profiles (latest posts); `posts` (string[]): Post links; `maxPostsPerSource` (integer): Max posts per profile or search; `incremental` (boolean): Only new posts since last run; `minLikes` (integer): Minimum likes; `strictKeywordMatch` (boolean): Search term must be in the post text.

```json
{"searchTerms": ["marketing"], "profiles": ["@nasa"]}
```

**`aurelix/tiktok-profile-scraper`**: `profiles` (string[]): Profiles; `maxVideosPerProfile` (integer): Max videos per profile; `incremental` (boolean): Only new videos since last run.

```json
{"profiles": ["@nasa", "@washingtonpost"], "maxVideosPerProfile": 5}
```

**`aurelix/youtube-comments-scraper`**: `videos` (string[]): Videos; `channels` (string[]): Channels (latest videos); `maxVideosPerChannel` (integer): Latest videos per channel; `maxCommentsPerVideo` (integer): Max comments per video; `sort` (string): Sort; `includeReplies` (boolean): Include replies; `maxRepliesPerComment` (integer): Max replies per comment.

**`aurelix/youtube-video-scraper`**: `searchTerms` (string[]): Search terms; `maxResults` (integer): Max videos per search, channel or playlist; `uploadDate` (string): Search: upload date; `videoType` (string): Search: type; `duration` (string): Search: duration; `features` (string[]): Search: features; `channels` (string[]): Channels; `channelTab` (string): Channel tab.

```json
{"searchTerms": ["coffee roasting"], "maxResults": 10}
```

## Cost

Listed prices on the Apify free plan; paid plans pay the same or less. Read the live price with `fetch-actor-details` before a large run, estimate results x price, and tell the user the estimate when it is over a few dollars.

- `aurelix/pinterest-scraper`: $0.0009 per pin ($0.90 per 1,000); $0.0015 per pin details; $0.0015 per profile result; $0.0003 per input checked; $0.002 start charge per run
- `aurelix/threads-profile-scraper`: $0.0008 per profile ($0.80 per 1,000); $0.0008 per post result; $0.0003 per profile checked (one profile that does not exist (first 10 per run free)); $0.0025 start charge per run
- `aurelix/threads-scraper`: $0.0008 per post ($0.80 per 1,000); $0.004 start charge per run
- `aurelix/tiktok-profile-scraper`: $0.0008 per video ($0.80 per 1,000); $0.002 per profile result; $0.0002 per profile checked; $0.002 start charge per run
- `aurelix/youtube-comments-scraper`: $0.0004 per comment ($0.40 per 1,000); $0.0001 per video checked; $0.001 start charge per run
- `aurelix/youtube-video-scraper`: $0.00025 per video ($0.25 per 1,000); $0.0086 start charge per run

## Output fields

- `aurelix/pinterest-scraper`: `type`, `status`, `source`, `input`, `query`, `pinId`, `url`, `title`, `description`, `link`, `domain`, `imageUrl`, `imageWidth`, `imageHeight`, `isVideo`, `videoUrls`, `isPromoted`, `isShopping`, `saves`, `comments`, `repins`, `reactions`, `createdAt`, `pinnerUsername`
- `aurelix/threads-profile-scraper`: `type`, `status`, `error`, `input`, `user_id`, `username`, `display_name`, `profile_url`, `bio`, `bio_links`, `follower_count`, `is_verified`, `profile_pic_url`, `source_url`, `scraped_at`
- `aurelix/threads-scraper`: `status`, `error`, `input`, `source_type`, `search_term`, `post_id`, `code`, `url`, `text`, `author_username`, `author_name`, `author_url`, `author_verified`, `published_at`, `like_count`, `reply_count`, `repost_count`, `quote_count`, `share_count`, `media_type`, `image_urls`, `video_urls`, `topic`, `mentions`
- `aurelix/tiktok-profile-scraper`: `type`, `status`, `username`, `video_id`, `url`, `caption`, `hashtags`, `created_at`, `views`, `likes`, `comments`, `shares`, `saves`, `is_pinned`, `is_photo_post`, `is_ad`, `duration_seconds`, `cover_url`, `music_title`, `music_author`, `music_original`, `input`, `source_url`, `scraped_at`
- `aurelix/youtube-comments-scraper`: `status`, `error`, `input`, `videoId`, `videoUrl`, `videoTitle`, `commentId`, `url`, `text`, `authorName`, `authorChannelId`, `authorChannelUrl`, `authorIsVerified`, `authorIsChannelOwner`, `likeCount`, `likeCountText`, `replyCount`, `isReply`, `parentId`, `isPinned`, `isHearted`, `isEdited`, `publishedTimeText`, `publishedAt`
- `aurelix/youtube-video-scraper`: `video_id`, `url`, `title`, `description`, `description_links`, `published_at`, `published_date`, `duration_seconds`, `view_count`, `like_count`, `comment_count`, `comment_count_text`, `channel_name`, `channel_id`, `channel_url`, `channel_handle`, `channel_subscribers`, `channel_subscribers_text`, `channel_verified`, `tags`, `hashtags`, `category`, `thumbnail_url`, `thumbnails`

## Tips

- Set the Actor's result limit to cap cost; most Actors stop at the limit you give.
- Inputs that take lists run every item in one run; prefer one run over many.
- Deliver a count, the table or file, and the dataset link `https://console.apify.com/storage/datasets/DATASET_ID`.
