# Documenting Your App

App owners decide how to organize and write their own folder. This guide offers suggestions to use, adapt or ignore.

## What every app needs

Only these items are required, so that people can find your app and use this repository safely:

- A page at `apps/<app-name>/README.md` that says what the app does, how to get it and where to get help
- An entry in the [app list](../apps/README.md) that links to that page
- An owner in [Personas](../governance/personas.md#developer)
- No secrets, private addresses, personal information or private strategy, including in images. This repository is public.

See [Managing Apps](../governance/managing-apps.md#add-an-app-to-this-repository) for the steps. Everything below is optional.

## What to consider including

| Category | Useful for | Ideas |
|---|---|---|
| Overview | Everyone | Purpose, who it is for, main features, where to find it |
| Access | Users | Who can use it, how to get access, sign-in steps |
| Install | Users | Supported devices, setup, updating, removing |
| Use | Users | Common tasks, examples, tips |
| Troubleshooting | Users | Common problems, known issues, how to get help |
| Features | Users and developers | What it does now and recent changes |
| Roadmap | Everyone | What is planned, as a page here or a link to your own repository |
| Developer notes | Developers | How it works, where the code is, how to contribute or take over |

Start with what people ask about most. A short, accurate page is better than a complete set of empty ones.

## How to organize your folder

A small app may need only a `README.md`. A larger one could use:

```text
apps/<app-name>/
  README.md
  user-guides/
  technical/
  images/
```

The [app template](../apps/_template/README.md) is a starting point. Rename, remove or add anything you like. Link your main pages from your `README.md` so readers can find them.

## Writing suggestions

- Write guides for someone new to the app, and explain technical terms.
- Cover one task per guide, with numbered steps and the expected result.
- Use headings, short paragraphs and tables to make pages easy to scan.
- Keep user instructions and developer detail on separate pages.
- Link to information that already exists instead of copying it.

## Images

- Store images in your app's folder, such as `apps/<app-name>/images/`.
- Use descriptive lowercase names, such as `login-screen.png`.
- Crop to the relevant area and keep files small.
- Describe the image in the square brackets, for people who cannot see it:

```markdown
![Login screen with the Sign in button highlighted](images/login-screen.png)
```

The path is relative to the page. From a page in `user-guides/`, use `../images/login-screen.png`.

## Diagrams

GitHub can draw diagrams from text using Mermaid, which keeps them easy to update:

````markdown
```mermaid
flowchart LR
  Member --> App
  App --> Data[Game data]
```
````

If you use a drawing tool, save the editable file next to the exported image so others can update it.

## Using an AI agent

The `add-app` skill sets up your folder, and the `document-app` and `write-guide` skills help you update it. They follow your app's existing style first and use this guide for suggestions. See [AGENTS.md](../AGENTS.md).
