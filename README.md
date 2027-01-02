# Saikat Tanti

I’m a full-stack engineer working with TypeScript, React, Next.js, Node.js and Python. I build web applications and developer tools, and I’m active in the FIEM ACM Student Chapter and XplOriCa Tech Community.

[Portfolio](https://saikattanti.dev) · [LinkedIn](https://linkedin.com/in/saikat-tanti-7375b2233) · [Email](mailto:saikattanti2005@gmail.com)

## Selected open-source contributions

### Context Canvas · Streaming performance

I batched incoming tokens by animation frame and updated risk counts incrementally. In a simulated burst of 2,000 tokens, the store published **one update instead of 2,000**. Stopping a stream still flushes pending text immediately.

[Merged PR #71](https://github.com/kishorm3795/context-canvas/pull/71) · [Issue #54](https://github.com/kishorm3795/context-canvas/issues/54)

### Compkeeper · CLI filtering

I added `--status` to `ck subs` and tested that filtering happens across all pages before sorting and limiting. This command finds the best scored submission even when it’s on a later page.

```sh
ck subs --status scored --sort score -n 1
```

[Merged PR #71](https://github.com/James-Liebel/compkeeper/pull/71) · [Issue #64](https://github.com/James-Liebel/compkeeper/issues/64)

## Projects

- **[Docs Auditor MCP](https://github.com/saikattanti/docs-auditor-mcp)** — A CLI and MCP server that checks quickstart commands, file paths and exports against the codebase.
- **[YouTube Summarizer](https://github.com/saikattanti/YouTube-Summarizer)** — A Chrome extension that summarizes videos using a Next.js backend and Gemini.
- **[Horizon Banking](https://github.com/saikattanti/banking)** — A Next.js dashboard for viewing accounts and tracking transactions.
- **[Farmly](https://github.com/saikattanti/farmly)** — A marketplace for buying fresh produce from local farmers.
