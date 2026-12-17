# prod-db-03

A roguelike that looks like an SSH session on a production database server. To anyone glancing at your screen, you're just someone in a terminal fixing a broken box.

It's a single HTML file with no dependencies, no tracking and no server code. Progress saves in your browser's localStorage.

## How to play

Something has gone very wrong on `prod-db-03`. Work your way down through five generated volumes, deal with the runaway processes you find, and kill `kpanicd` in the core of the last volume. Then run `fsck` to win.

- Type `help` for the full command list: `ls`, `cd`, `ps`, `kill`, `cat`, `cp`, `apply`, `top`, `df`, `tree`, `fsck` and more.
- Pick up `.patch`, `.swap` and `.key` files and `apply` them to get stronger. Keys unlock root-owned directories.
- Watch your memory in `top`. Run out and the session dies.
- **Tab** completes, **Up/Down** walk history, **Ctrl+L** clears the screen.

### Boss key

Press **Esc** and the game turns into a scrolling `journalctl -f` log. Press **Esc** again to come back.

## Run it locally

Open `site/index.html` in a browser. That's it.

## Deploy your own copy

This repo is set up as an assets-only Cloudflare Worker: the config points at `site/` and there is no Worker script. Copy the example config first (`wrangler.jsonc` is gitignored, so your own settings stay out of the repo):

    cp wrangler.example.jsonc wrangler.jsonc
    npx wrangler login
    npx wrangler deploy

It goes live at `https://prod-db-03.<your-subdomain>.workers.dev`. Change `"name"` in `wrangler.jsonc` to pick a different subdomain. To update, edit `site/index.html` and deploy again.

Any static host works too (GitHub Pages, Netlify and so on): publish the `site/` folder. `site/_headers` uses Cloudflare and Netlify syntax and is ignored elsewhere.

### Search engines

The site asks search engines not to index it (`robots.txt`, an `X-Robots-Tag` header in `_headers`, and a `noindex` meta tag), so it stays out of search results. Remove all three if you want it to be findable.

## Project layout

    site/
      index.html    the whole game
      favicon.svg
      _headers      noindex and referrer headers
      robots.txt
    wrangler.example.jsonc  Cloudflare Workers config template (assets only)
