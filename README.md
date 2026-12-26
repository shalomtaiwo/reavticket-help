# ReavTicket help

The articles for ReavTicket's help site, made with ReavPages. One folder per section, one `.md` file per article.

## How it gets on the site

Import a zip of this folder in ReavPages (**Docs → Import docs → Zip file**). `docs.json` lists the sections and the order of the articles, so add new articles there too. This README isn't published.

The API reference is `openapi.yaml`. It's added on its own, in ReavPages under **Docs → API reference**. When the API changes, change this file and upload it there again.

## Writing an article

- Start with one `# Title`. It becomes the page's title.
- Follow it with one or two sentences on what the reader will get done.
- Use the exact words on the screen, in **bold**, for buttons and fields.
- Say which plan a feature needs, if it isn't on every plan.
- Notes: `<Note>…</Note>`, `<Tip>…</Tip>`, `<Warning>…</Warning>`. Steps: a numbered list.
- Link to other articles by their file, such as `[Invite your team](invite-your-team.md)`. Only link to articles that exist.
- Check every step against the app before publishing.
