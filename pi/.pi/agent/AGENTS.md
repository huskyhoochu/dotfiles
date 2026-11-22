# Web access

Web search, URL fetching, PDF/YouTube/video reading, and source evidence all come from the installed `pi-web-access` package. Use its built-in tools directly: `web_search`, `fetch_content`, `source_check`, `get_search_content`.

Do not shell out to ad-hoc python or curl search scripts (the old tavily/exa/brave/perplexity CLI wrappers under `skills/web-research/scripts` were removed); configured API keys live in `~/.pi/agent/web-search.json`, so the tools pick up Exa, Tavily, and Gemini without any env setup.

Use `web_search` with 2-4 varied angle queries and `provider: ["exa"]` when semantic (neural) coverage matters. Summarize results in Korean with source links when the user asked in Korean.
