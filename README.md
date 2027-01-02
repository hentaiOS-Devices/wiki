# helluvaOS wiki

The pages of the helluvaOS wiki, as plain Markdown.

| Directory | For | On the site |
| --- | --- | --- |
| `user` | People who use helluvaOS | `/wiki/` |
| `maintainers` | People who build it | `/maintainers/` |

The design is not in this repository. The site turns the structure of a page into cards, steps and rows. An agent gets
the same file, so a page must also make sense as plain text.

The two directories have different forms. `user` has short pages with their place in the menu at the top of the file.
`maintainers` is an Obsidian vault: open that directory as a vault.

## Rules for agents

An agent often gets one page alone. So the site puts the callout of the start page (`user/index.md` or
`maintainers/Start Here.md`) at the top of each page that an agent gets. Keep it short. Without it, the build stops.

## Write a note for maintainers

One file is one note. Its name is the title and the address: `references/Build AOSP.md` is `/maintainers/build-aosp/`.
Start the note with `# Title`. The directory does not change the address, so two notes cannot have the same name.

- **The menu:** `Start Here.md` makes it. Each `## Group` has a table with one row for each note: what the reader needs,
  then `[[Note]]`. Every note must be there one time. The first group is the way from the start to a release. The first
  column is also the description of the note.
- **Properties:** `tags`, `aliases`, `reviewed`, and `status: preliminary`, which the page shows.
- **Links:** `[[Note]]`, `[[Note#Heading]]` and `[[Note|text]]`. `SKILL.md` uses links to files, because an agent reads it
  outside Obsidian. A page in `user` links here with `../maintainers/Start%20Here.md`.
- **Callouts:** `> [!note]`, `info`, `tip`, `important`, `warning` or `caution`, with a title if you want one.

## Write a page for users

One file is one page, and its name is the address: `user/install.md` is `/wiki/install/`. Write short sentences. Say what
to do, then why. Do not explain what a reader of this wiki already knows.

The top of the file:

| Key | What it does |
| --- | --- |
| `title`, `description` | The name of the page, and the line on its card. |
| `group`, `order` | Its place in the menu. The groups are in `index.md`. |
| `next` | The page that comes after this one. |
| `icon` | The icon on its card. |
| `picture` | The picture on its card and at the top of the page. Each page under Features needs one. |
| `highlight` | `true` makes the card white. Only one page of each wiki can have it. |
| `button` | The label of a button below the first paragraph. It has no link yet. |
| `art` | For a chapter with a list: one icon or picture for each entry, in the same order. |

The icons and pictures are part of the site. Use a name that another page uses, or ask us for a new one.

`index.md` is the start page. Its `groups` are the parts of the menu, in order. Its text goes only to agents.

The rest is Markdown:

| You write | The page shows |
| --- | --- |
| The first paragraph | The introduction beside the title |
| `## Chapter` | A chapter, with a button in the bar at the top |
| A list where each entry starts with `**bold**` | Rows, or cards if the chapter has `art`. `1.` adds numbers to pictures. |
| `**Settings > Page > Switch (Off at first)**` alone in a paragraph | The way through the settings. The text in brackets adds a switch. |
| `### Heading` | A small heading in a chapter |
| `> [!WARNING]` | A warning. The other callouts of the maintainer notes work too. |
| A code block, with a file name after the language | Code with a copy button |
| Two chapters in a row with only a code block | Two panels side by side |
| A table | Rows |

A link to another page is the file: `[guide](unlock.md)`, `[chapter](install.md#before-you-start)`, or
`[other wiki](../maintainers/Start%20Here.md)`. All other links must start with `https://`.

These stop the build in both directories, and the old site stays up: HTML, images, headings other than `##` and `###`, two
equal headings in one page, a link that leads nowhere, and a name of an icon or picture that does not exist. Do not name
a device whose repositories are private. The landing page
links to `devices.md`, `install.md` (chapter "From the browser"), `unlock.md` and `updates.md`, so ask us before you
rename one of these.
