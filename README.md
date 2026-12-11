# Etchv documentation

The content of [etchv.com/docs](https://etchv.com/docs). Report problems at hello@etchv.com.

Each page is an MDX file in `content/`. `docs.json` lists the pages in sidebar order with each page's address (`slug`), sidebar label (`title`), page heading (`heading`), `description` and the date it was last `updated`. Every page is also available as Markdown at its address plus `.md`, such as [etchv.com/docs/quickstart.md](https://etchv.com/docs/quickstart.md).

## Writing a page

- Lead with the result or the action, then a working example. At most two sentences come before the first code block or table on quickstart, API reference and SDK pages.
- The `description` in `docs.json` is the page's lead paragraph: at most 155 characters, and not repeated in the body.
- Keep each paragraph to one point, at most three sentences. Use tables for options, limits, statuses, headers, error codes and response fields.
- State a fact once. Link to the shared billing, retry, retention and storage rules instead of repeating them.
- Headings start at `##` and are task or noun phrases, never numbered. End the page with "Next steps": two to four `<Card>` links.
- Keep requirements and security steps visible. Use `<Details title="…">` for optional recipes or deeper reference material, at most three per page; keep headings and the page's main example outside disclosures.
- Use `<Endpoint method="…" path="…" />` to open an API reference page and `<Facts>` with three `<Fact label="…">` entries for a short endpoint summary.
- Use `<Figure src="…" alt="…" width={…} height={…} caption="…" />` for an image that shows the result of a call or where to click. Responses and terminal output stay as code blocks.
- Preserve existing section IDs when moving or renaming content (`## <span id="old-id" />New heading`), and check examples against the API or SDK implementation.
- Change a page's `updated` date in `docs.json` when its content changes.

The website renders these MDX files directly. Its documentation checks cover rendering, outlines, internal links, section IDs, title and description lengths, and concise paragraphs.
