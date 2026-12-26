# Search Console Tool (MCP)

Work with your [Google Search Console](https://search.google.com/search-console) and Bing Webmaster Tools data from your AI assistant: search performance by query, page, country or device, keyword research with monthly search volume, page inspection, sitemaps and page submission for the websites in your [Search Console Tool](https://searchconsoletool.com) account.

This repository holds the plugin manifests only. The server is hosted at `https://searchconsoletool.com/api/mcp` (streamable HTTP, OAuth 2.1).

## Connect

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=search-console-tool&config=%7B%22url%22%3A%22https%3A%2F%2Fsearchconsoletool.com%2Fapi%2Fmcp%22%7D)

Add `https://searchconsoletool.com/api/mcp` as a remote MCP server. Your app opens a searchconsoletool.com sign in page; press **Allow**. No API key is needed. [Create an account](https://searchconsoletool.com/signup/) and connect Google Search Console or Bing Webmaster Tools for your website first.

```json
{
  "mcpServers": {
    "search-console-tool": { "url": "https://searchconsoletool.com/api/mcp" }
  }
}
```

Gemini CLI uses `httpUrl` instead of `url`; see `gemini-extension.json`. Apps without OAuth can send an API key (dashboard, Settings, API access) as "Authorization: Bearer <key>".

## Try

- Which queries brought the most clicks to my site in the last 28 days, and how does that compare with the 28 days before?
- Find keyword ideas for "cold brew coffee" in the United States with Google search volume.
- Are these three pages indexed on Google and Bing? If one is not, submit it to Google.

## Good to know

- The server only sees websites you added to your own account.
- Submitting a page asks Google or Bing to crawl it; the search engine decides whether and when it is indexed.
- On the consent screen you can allow reading only. Disconnect an app at any time under Settings, Connected apps.
- It cannot change your account, connect or remove search engines, or see your password.

[Documentation](https://searchconsoletool.com/developers/) - [Privacy](https://searchconsoletool.com/privacy/) - [Terms](https://searchconsoletool.com/terms/) - [Support](https://searchconsoletool.com/contact/)
