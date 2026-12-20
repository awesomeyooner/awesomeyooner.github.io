# Guide on Updating this Website

## Creating New Pages

Add `.md` or `.html` file under `/_pages`

Then add the file in `/_data/navigation.yml`

Here's an example entry

**navigation.yml**
```yaml
- title: "My Cool Page"
    url: /my-cool-page/
```

**my_cool_page.md**
```markdown
---
permalink: /
title: "Home"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

## Hello World!

Add your stuff here!
```

## Porfolio

Add a `.md` or `.html` file under `/_portfolio`, use this template

```markdown
---
title: "My Project"
date_label: "June 2026"
github: "https://github.com/username/MyProject"
header:
    teaser: "/images/portfolio/my_project/image.png"
excerpt: "Add your project description!"
collection: portfolio
---

Project Stuff! You can just copy paste your GitHub repo's README

```

The portfolio landing page uses `/_includes/archive-single.html`

Each portfolio entry page uses `/_layouts/single.html`

The CSS is `/_sass/layout/_archive.scss`