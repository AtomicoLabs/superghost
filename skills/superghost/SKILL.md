---
name: superghost
description: Use when the user wants to read or change a SuperGhost or Ghost blog, including posts, pages, tags, newsletters, images, settings, or a theme. Requires the SuperGhost MCP. Read a theme before saving it, send the complete file set, and activate only when the user asks.
---

# SuperGhost

The MCP server is `https://superghost.ai/mcp`. The first call opens a SuperGhost sign-in. Use the account that owns the blog. If a tool returns `not allowed` or `scope is missing`, the grant is missing `content` or `themes`. Ask the user to reconnect and allow both.

Tools return a JSON string in the text content. Parse it. An `error` field means the call failed.

## Which tool

Content and settings use `ghost`. Themes use the theme tools. `ghost` refuses theme upload, theme activate, theme writes, settings writes, sessions, users, integrations, and webhooks.

Call `list_themes` before any other tool when the blog or theme is not already known. It returns `themes`, `versions`, and `blogs`. `blogs[].id` is the `blog_id`. `blogs[].active_theme` and `active_version` show what is live.

## Posts, pages, tags, newsletters, images

`ghost` arguments:

- `blog_id` (required)
- `path` (required), a Ghost Admin API path such as `/posts/` or `/posts/{id}/`
- `method`: `GET`, `POST`, `PUT`, or `DELETE`. Defaults to GET
- `body`: the JSON Ghost Admin API v6 expects, for writes
- `image_base64`, `filename`, and `content_type` for an image upload. The image must be under 5 MB

Allowed paths start with `/posts`, `/pages`, `/tags`, `/images`, `/newsletters`, `/settings`, or `/themes`. `/settings` and `/themes` are GET only. Do not invent a host or put `https://` in `path`.

Read a record before updating it. Leave `status` as `draft` unless the user asked to publish. Show the title and the resulting status after a write.

## Themes

`read_theme` takes `slug`. Add `version_id` only to read an older version. The result includes every file.

Edit from that file set. `write_theme` saves the next version and needs:

- `slug`: starts with a letter, then lowercase letters, numbers, or hyphens, at most 41 characters
- `name`: optional display name
- `files`: the complete theme, not a patch. Each item is `{ "path", "body" }`

`package.json` is required and its `name` must equal `slug`. Slugs `slow`, `source`, and `casper` are reserved. Paths are relative, with no `..`. Allowed suffixes are `hbs`, `css`, `js`, `json`, `md`, `txt`, and `svg`. Send text. At most 200 files, 256 KB each, 2 MB total.

A save runs gscan for Ghost 6. Fatal errors reject the version. Read the error, fix the files, and save again. Warnings come back in `report` and do not block the save. A successful save returns `version_id` and `number`. It does not change the live blog.

`install_theme` takes `blog_id` and `version_id`. It uploads that version and does not activate it.

`activate_theme` makes a version live. Pass `blog_id` and `version_id`. To restore the built-in theme, pass `blog_id` and `theme` set to `slow`, with no `version_id`. Activate only when the user asked to make the change live. After activation, say which theme is live and which version.

Do not overwrite `slow`. Do not activate a version that failed to save.
