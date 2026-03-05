# Personal Site

Hugo-based personal site and blog using the [m10c](https://github.com/vaga/hugo-theme-m10c) theme.

## Prerequisites

- [Hugo](https://gohugo.io/installation/) (extended version recommended)

## Local Development

```bash
hugo server -D
```

The `-D` flag includes draft posts. The site will be available at `http://localhost:1313`.

## Adding a New Article

### 1. Create the post directory and file

Each post lives in its own directory under `content/posts/`. Create a new directory and markdown file:

```bash
mkdir content/posts/my-post-title
touch content/posts/my-post-title/my-post-title.md
```

Or use Hugo's built-in scaffolding:

```bash
hugo new posts/my-post-title/my-post-title.md
```

### 2. Add front matter

Open the new `.md` file and add the front matter at the top:

```markdown
---
title: "My Post Title"
date: 2024-01-01T12:00:00-05:00
draft: true
type: "post"
---

Your content here...
```

### 3. Write the article

Write your content in Markdown below the front matter. The site supports:

- Standard Markdown syntax
- Syntax-highlighted code blocks via Hugo's `highlight` shortcode:

  ```
  {{< highlight go "" >}}
  // your code here
  {{< / highlight >}}
  ```

- Figures with captions:

  ```
  {{< figure src="/posts/my-post-title/my-image.png" width="100%" >}}
  ```

### 4. Add images (optional)

Place any images in the same directory as your post file:

```
content/posts/my-post-title/
  my-post-title.md
  my-image.png
```

Reference them in your post using the path `/posts/my-post-title/my-image.png`.

## Publishing

### 1. Mark the post as non-draft

In the post's front matter, set:

```markdown
draft: false
```

### 2. Build the site

```bash
hugo
```

This generates the static site into the `public/` directory.

### 3. Deploy

Commit and push your changes:

```bash
git add content/posts/my-post-title/
git commit -m "Add article: My Post Title"
git push origin master
```

Deploy the contents of `public/` to your hosting provider, or trigger your CI/CD pipeline if one is configured.
