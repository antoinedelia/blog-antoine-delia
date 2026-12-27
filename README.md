<div align="center">

# 🌙 blog.antoinedelia.fr

**My personal blog: short stories, music, travels and late-night thoughts, in French.**

[![Build and Deploy](https://github.com/antoinedelia/blog-antoine-delia/actions/workflows/main.yml/badge.svg?branch=master)](https://github.com/antoinedelia/blog-antoine-delia/actions/workflows/main.yml)
![Hugo](https://img.shields.io/badge/Hugo-17484a?logo=hugo&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-17484a?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-S3_+_CloudFront-17484a)

<a href="https://blog.antoinedelia.fr"><img src=".github/images/hero.webp" alt="Home page of the blog on desktop in light mode and on a phone in dark mode, with a banner based on Edward Hopper's Nighthawks" width="100%"></a>

### [Read the blog →](https://blog.antoinedelia.fr)

[📚 Stories](https://blog.antoinedelia.fr/categories/r%C3%A9cits/) · [🎧 Music](https://blog.antoinedelia.fr/categories/musique/) · [🎬 Culture Club](https://blog.antoinedelia.fr/categories/culture-club/) · [📡 RSS](https://blog.antoinedelia.fr/index.xml)

</div>

## 📖 Where to start

| Fiction | Real life | Music |
| :---: | :---: | :---: |
| <a href="https://blog.antoinedelia.fr/2018/06/12/dernier-jour-chapitre-1/"><img src=".github/images/stories.webp" alt="First lines of the story Dernier Jour, in dark mode"></a> | <a href="https://blog.antoinedelia.fr/2024/11/11/comment-jai-termine-mon-premier-marathon/"><img src=".github/images/marathon.webp" alt="Antoine running the Toulouse marathon"></a> | <a href="https://blog.antoinedelia.fr/2018/08/12/music-mania-1/"><img src=".github/images/music.webp" alt="An album recommendation from Music Mania"></a> |

- 🎤 **[Dernier Jour](https://blog.antoinedelia.fr/2018/06/12/dernier-jour-chapitre-1/)**: Liam, a world-famous DJ, is about to close the biggest electronic festival on Earth. A story in 9 chapters.
- 💔 **[I have a dream](https://blog.antoinedelia.fr/2017/10/18/i-have-a-dream-1/)**: a young teacher, a phone number on a scrap of paper, and a broken heart. A story in 8 parts.
- 🥐 **[Chocolatine](https://blog.antoinedelia.fr/2017/07/06/chocolatine-1/)**: every morning, Ralph watches a stranger buy a chocolatine. A story in 3 parts, and yes, that is the correct word.
- 🏃 **[Comment j'ai terminé mon premier marathon](https://blog.antoinedelia.fr/2024/11/11/comment-jai-termine-mon-premier-marathon/)**: from hating running to 42 km through Toulouse.
- 🎨 **[Les Noctambules](https://blog.antoinedelia.fr/2017/01/31/les-noctambules/)**: why Edward Hopper's *Nighthawks* is on the banner. Look closely, someone new is sitting at the bar.

## 🚀 Run it locally

You need [Hugo](https://gohugo.io/installation/), in the version set in [`action.yml`](.github/actions/build/action.yml). The theme is a git submodule, hence the extra option:

```sh
git clone --recurse-submodules https://github.com/antoinedelia/blog-antoine-delia.git
cd blog-antoine-delia/blog
hugo serve --buildDrafts
```

Then open <http://localhost:1313>. The search page needs an index, which [Pagefind](https://pagefind.app) builds from the finished site. To try it, run `hugo && npx pagefind --serve` instead.

## ✍️ Write a post

Add a Markdown file to `blog/content/post/`, named like `2024-11-11-my-post.md`:

```yaml
---
title: My post
author: Antoine Delia
type: post
date: 2024-11-11T10:00:00+00:00
url: /2024/11/11/my-post/
tags:
    - Personnel
categories: [ Personnel ]
draft: true
---
```

Open a pull request to see the post in a preview, even while it is a draft. Remove `draft: true` when it is ready. Images go in `blog/static/img/my-post/`, and are used as `/img/my-post/photo.jpg`.

## 🏗️ From commit to cloud

```mermaid
flowchart LR
    PR[Pull request] --> Preview[Preview on GitHub Pages]
    PR --> Plan[Terraform plan]
    PR -->|merge| Master[master]
    Master --> Apply[Terraform apply]
    Apply --> S3[(S3 bucket)]
    S3 --> CF[CloudFront]
    CF --> Site([blog.antoinedelia.fr])
```

- **Opening a pull request** publishes a preview (see "View deployment" on the pull request) and shows the Terraform plan if the infrastructure changed. The preview is removed when the pull request is closed.
- **Merging into `master`** deploys only what changed: the posts, the infrastructure, or both.

## 🗂️ Project structure

```text
blog/
├── config.toml       Site settings
├── pagefind.yml      Search settings
├── content/post/     The posts, in Markdown
├── layouts/          Changes made on top of the theme
├── static/img/       Images
└── themes/           Clean White theme (git submodule)
terraform/            AWS infrastructure
.github/actions/      Build of the site and its search index
.github/workflows/    Previews and deployment
```

Theme: [Clean White](https://github.com/zhaohuabing/hugo-theme-cleanwhite) by Huabing Zhao.
