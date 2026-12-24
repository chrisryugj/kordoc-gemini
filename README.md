# KorDoc for Gemini CLI

Check Korean public document notation and budget arithmetic before sharing a draft. This extension connects Gemini CLI to two read-only tools on the [KorDoc](https://github.com/chrisryugj/kordoc) server.

## Install

```sh
gemini extensions install https://github.com/chrisryugj/kordoc-gemini
```

Restart Gemini CLI and use `/mcp` to check the connection. Review each tool request before approving it.

## Try a public example

- Ask `check_gongmun` to check the date notation in the sample text `회의 2026-07-18 개최`.
- Ask `check_budget` to verify `21,400원 × 1,400명 × 12월 = 359,600천원`. The calculated total is 359,520 thousand won.

Only send short, public examples of up to 2,000 characters. The remote tools receive the selected text at `https://mcp.gomdori.app/kordoc`. They cannot open local files, fetch URLs or change documents. Omit personal information, credentials and internal documents. No account or API key is required. Follow any retry delay the service returns.

[Privacy](https://mcp.gomdori.app/kordoc/privacy) · [Terms](https://mcp.gomdori.app/kordoc/terms)

Remove the extension with `gemini extensions uninstall kordoc`.
