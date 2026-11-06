# DeGallery Agent Skills

This directory contains Agent Skills for developers integrating DeGallery. Each skill is a self-contained folder with a `SKILL.md`; these are instruction files for compatible AI agents, not npm packages.

## Install

Install the four DeGallery skills from the current checkout:

```bash
npx skills add . --skill degallery-overview degallery-javascript degallery-react degallery-auth-and-private-media
```

Install the four DeGallery skills from the public source:

```bash
npx skills add mmpotulo28/degallery-agent-skills --skill degallery-overview degallery-javascript degallery-react degallery-auth-and-private-media
```

Install one skill by choosing one name after `--skill`, for example `npx skills add mmpotulo28/degallery-agent-skills --skill degallery-react`.

The product monorepo remains private. Keep this directory as the canonical source and synchronize only its contents to the public skills repository, so the skills do not expose unrelated product code.

## Skills

| Skill | Use it for |
| --- | --- |
| `degallery-overview` | Understanding DeGallery concepts and choosing an integration package |
| `degallery-javascript` | Using `@degallery/sdk` or `@degallery/node`, including gallery reads and uploads |
| `degallery-react` | Installing the React package and rendering galleries |
| `degallery-auth-and-private-media` | Choosing browser-safe credentials and authorizing private media |

## Maintenance

- Keep each skill focused on one integration task and make its `description` specific enough for an agent to select it when relevant.
- Check examples against the published package READMEs and developer documentation before changing them. Treat runtime behavior in source and current package documentation as the source for supported behavior; do not present roadmap or unverified provider behavior as available.
- Keep secrets, real credentials, customer data, and signed URLs out of examples. Use placeholders and environment variables for server-side secrets.
- When package APIs change, update the affected skill and its examples in the same change. Recheck all referenced URLs and internal links.
- Validate each `SKILL.md` frontmatter and folder name, then test installs with the Skills CLI against both the local source and public GitHub mirror after synchronizing changes.

Official references: [DeGallery developer documentation](https://docs.degallery.dev), [JavaScript SDK](https://docs.degallery.dev/docs/javascript/get-started), [React integration](https://docs.degallery.dev/docs/react/gallery), [Skills CLI](https://www.skills.sh/docs/cli).
