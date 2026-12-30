# helluvaOS wiki

The pages of the helluvaOS wiki, as plain Markdown.

| Directory | For | On the site |
| --- | --- | --- |
| `user` | People who use helluvaOS | `/wiki/` |
| `maintainers` | People who build it | `/maintainers/` |

The design is not in this repository. The site turns the structure of a page into cards, steps and rows. An agent gets
the same file, so a page must also make sense as plain text.

## Write a page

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

`index.md` is the start page. Its `groups` are the parts of the menu, in order. Its text goes only into `llms.txt`, as
rules for an agent.

The rest is Markdown:

| You write | The page shows |
| --- | --- |
| The first paragraph | The introduction beside the title |
| `## Chapter` | A chapter, with a button in the bar at the top |
| A list where each entry starts with `**bold**` | Rows, or cards if the chapter has `art`. `1.` adds numbers to pictures. |
| `**Settings > Page > Switch (Off at first)**` alone in a paragraph | The way through the settings. The text in brackets adds a switch. |
| `> [!WARNING]` | A warning |
| A code block, with a file name after the language | Code with a copy button |
| Two chapters in a row with only a code block | Two panels side by side |
| A table | Rows |

A link to another page is the file: `[guide](unlock.md)`, `[chapter](check.md#check-a-release)`, or
`[other wiki](../maintainers/index.md)`. All other links must start with `https://`.

These stop the build, and the old site stays up: HTML, images, headings other than `##`, a link that leads nowhere,
a name of an icon or picture that does not exist, and a list entry with more than one paragraph. The landing page
links to `devices.md`, `install.md` (chapter "From the browser"), `unlock.md` and `updates.md`, so ask us before you
rename one of these.
