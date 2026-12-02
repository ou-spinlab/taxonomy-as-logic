# Project website (GitHub Pages)

A single static page: `index.html` + `static/` (paper PDF, figures).
It is published from the public repo `ou-spinlab/taxonomy-as-logic`
at https://ou-spinlab.github.io/taxonomy-as-logic/

## Update the site

Copy `index.html`, `demo_link.txt`, `demo_link_flowers.txt` and
`static/` into `~/taxonomy-as-logic`, then commit and push.

## Live demos

GitHub Pages cannot run a model, so each demo runs on a lab computer
as a Gradio share link (valid 72 hours). The page reads the links from:

- `demo_link.txt`: bird demo
- `demo_link_flowers.txt`: flower demo

Each file holds two lines: the https link, then the start time (UTC).
For birds, `python -m live_demo.app --share --publish` writes and pushes
the file for you. For flowers, paste the share link and the time into
`demo_link_flowers.txt` and push. Write `offline` to take a demo down.

The QR codes on the slides point to `#demo-birds` and `#demo-flowers`.

To update the paper, replace `static/paper.pdf`.
