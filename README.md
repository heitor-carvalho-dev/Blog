# Useless Blog

A personal blog . Posts are plain Markdown files, rendered on the server with Blazor. No database, and no JavaScript written by hand.

> https://uselessblog-agf0gmfddgd2a0cr.brazilsouth-01.azurewebsites.net

## Features

- Posts written in Markdown, with tables, task lists, footnotes and more (via [Markdig](https://github.com/xoofx/markdig))
- Themes discovered automatically from each post's metadata
- Optional cover image for each theme
- Static server-side rendering (no SignalR or WebAssembly)

## Tech stack

- .NET 10 / ASP.NET Core
- Blazor (Static SSR)
- Markdig
- GitHub Actions and Azure App Service

## Getting started

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
git clone https://github.com/heitor-carvalho-dev/Blog.git
cd Blog/src/Blog
dotnet run
```

Then open the address shown in the terminal.

## Writing a post

Create a `.md` file in `src/Blog/Content/Posts/`:

```markdown
---
title: My title
theme: Web Development
date: 2026-12-30
summary: A short summary
---

Your content here...
```

The file name becomes the URL: `my-post.md` is served at `/posts/my-post`.

| Field     | If omitted                                                 |
| --------- | ---------------------------------------------------------- |
| `title`   | The file name is used                                      |
| `theme`   | `General`                                                  |
| `date`    | The file creation date is used (setting it is recommended) |
| `summary` | Empty                                                      |

Posts are loaded once and cached in memory, so **restart the app** after adding or editing one.

### Images

Put post images in `src/Blog/wwwroot/img/posts/` and reference them from the root:

```markdown
![Description](/img/posts/my-image.png)
```

### Theme covers

Add an image to `src/Blog/wwwroot/img/themes/`, named after the theme's URL slug with the first letter of each word in uppercase and the rest in lowercase:

| Theme             | File name             |
| ----------------- | --------------------- |
| `Database`        | `Database.jpg`        |
| `Web Development` | `Web-Development.png` |
| `DevOps`          | `Devops.jpg`          |

Accepted formats: `jpg`, `jpeg`, `png`, `webp`, `avif` and `svg`. File names are case-sensitive on Linux. Themes without an image get a blue gradient.

## Project structure

```
src/Blog/
├── Components/      # Layout and pages (home, theme, post)
├── Content/Posts/   # Markdown posts
├── Models/          # Post and Theme records
├── Services/        # PostService: reads and parses the posts
├── wwwroot/         # CSS and images
└── Program.cs       # App setup
```

## Deployment

Every push to `main` triggers a GitHub Actions workflow that builds the project and deploys it to Azure App Service. If you fork the repository, change `app-name` and the publish profile secret in `.github/workflows/main_uselessblog.yml`.

## Author

Heitor Carvalho ([LinkedIn](https://www.linkedin.com/in/heitor--carvalho/))