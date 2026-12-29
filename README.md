# AI 時代的傳統技藝

[AI 時代的傳統技藝](https://qqgnoe466263.github.io/) is a personal learning journal built with [Hugo](https://gohugo.io/) and [PaperMod](https://github.com/adityatelange/hugo-PaperMod). GitHub Actions deploys the site to GitHub Pages on each push to `main`.

## Preview locally

From the project root, run the following command and open [localhost:1313](http://localhost:1313/).

```sh
hugo server -D
```

The preview includes drafts and refreshes when you save a file. Press Ctrl+C to stop the server.

## Preview on another device

To preview the site on the same network, replace `LAN_IP` with this computer’s local IPv4 address. You can run this in a second terminal while the local preview is open. **Anyone who can reach this preview can read all drafts.** Omit `--buildDrafts` to hide them.

```sh
hugo server --buildDrafts --bind LAN_IP --baseURL http://LAN_IP:1313/ --port 1313 --renderToMemory --noBuildLock --disableFastRender
```

Open `http://LAN_IP:1313/` on the other device.

## Edit the home page

The site title is in `hugo.yaml`. Add Markdown below the second `---` in [content/_index.md](content/_index.md) to show an introduction above the posts. Leave it blank to show only the posts.

## Organize posts in folders

The home page builds its **Folders** tree from `content/posts/`. Give each folder and subfolder an `_index.md` with a title, as in [Life](content/posts/Life/_index.md). New posts in that folder appear in the tree automatically. For example, run `hugo new content posts/Life/my-note.md` to start a note in Life.

## Write a note

In the project root, replace `my-note` with a short filename for the new post.

```sh
hugo new content posts/my-note.md
```

Edit the title and body in `content/posts/my-note.md`. The headings come from the [post template](archetypes/posts.md). Change or remove them as needed.

For each note, choose one to three English tags. Replace `tags: []` in the front matter with a list such as `tags: ["Reflection", "Learning Goals"]`. Readers can click a tag below the post to find related notes or search by tag name.

New posts start as drafts. Keep `draft: true` while writing. Both preview commands above show drafts. **Anyone can read drafts pushed to this public repository**, even though Hugo excludes them from the published site.

To publish a post, set `draft: false`, commit the change, and push to `main`.

## Set up another computer

Install [Hugo 0.172.4](https://github.com/gohugoio/hugo/releases/tag/v0.172.4) and clone the site and its theme together.

```sh
git clone --recurse-submodules https://github.com/qqgnoe466263/qqgnoe466263.github.io.git
cd qqgnoe466263.github.io
```

If the theme is missing from an existing checkout, run `git submodule update --init --recursive`.
