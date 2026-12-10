# Writing PR Descriptions And Release Notes

Open with one short, factual paragraph that gives readers the main change and any action they need to take. Keep that paragraph visible. If supporting detail runs past a few lines, place it in a collapsed block. Use `Details` as the summary text and leave a blank line after `</summary>` and before `</details>` so GitHub renders the Markdown.

```markdown
<details>
<summary>Details</summary>

...

</details>
```

Use a structured text argument when a suitable connector supports the operation. For multiline Markdown sent through `gh`, write a UTF-8 file with real newlines. Use `--body-file` for PR descriptions and `--notes-file` for release notes.

Use a file tool, a quoted heredoc, or an argument API that preserves literal backticks, dollar signs and command substitutions. Store the file in the harness-provided scratchpad or in `<repository>/.build/tmp/`, creating the directory if needed.
