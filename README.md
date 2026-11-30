# May Lab website

Edit a file on github.com and commit; the site rebuilds automatically.

| To change | Edit |
|---|---|
| Lab name, tagline, university, contact | `_config.yml` |
| People and alumni | `_data/people.yml` (photos in `assets/img/people/`) |
| News (the menu link appears once there is an item) | `_data/news.yml` |
| Publications | `_bibliography/papers.bib` |
| Research areas | one Markdown file each in `_research/` |
| Join us | `join.md` |
| Colors | top of `assets/css/style.css` |

When adding the first entry to `people.yml` or `news.yml`, replace the `[]` with it.

A research area, for example `_research/my-topic.md`:

```
---
title: My topic
order: 1
summary: One sentence for the card.
image: /assets/img/my-topic.jpg      # optional
image_alt: Describe the image        # optional
collaborators: Names                 # optional
funding: Grant                       # optional
---
A paragraph or more about the work.
```

Preview locally: `bin/preview`, then open http://localhost:4000/may-lab-home/
