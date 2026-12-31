# Git State Lab · BugCharm

Learn what Git is doing, not just which command to type. Git State Lab is a Persian-language interactive learning environment for exploring version control through visual file states, commit graphs, and practice exercises.

**[Open the live lab](https://git-portal-lab-github.vercel.app/)** · [Companion workshop materials](https://github.com/shokoofe-akbari/GitAndGitHubWorkshop) · [Persian deployment guide](README.fa.md)

## Try a five-minute exercise

1. Open **State Lab**. The initial working directory contains `app.js`, `README.md`, and `style.css`.
2. Run `git add app.js`. The app.js card moves to **Staging Area**; the other two files stay in the working directory.
3. Run `git commit -m "feat: snapshot"`. The staged card moves to **Local Repository**.
4. Run `git push -u origin main`. The committed card moves to **Remote Repository**.

These are simulations inside the lab: they do not execute shell commands, make real commits, contact GitHub, or require GitHub credentials. A real Git repository stores snapshots and references rather than moving files between physical folders.

## Explore the lab

| Section | What to practice |
| --- | --- |
| Home & Roadmap | Follow the learning path from basic Git concepts to collaboration. |
| State Lab | Stage, commit, push, fetch, pull, and undo changes in a simulated workspace. |
| Git Graph | Compare fast-forward merges, merge commits, squash merges, and rebasing; build a custom commit sequence. |
| Quiz + Order | Check your understanding and arrange command sequences. |
| Commands | Search command syntax and Persian explanations before experimenting. |

## Run locally

Prerequisite: Node.js 20.19+ (see the project's engine requirement) and npm.

```bash
git clone https://github.com/shokoofe-akbari/git-portal-lab-github.git
cd git-portal-lab-github
npm ci
npm run dev
```

Open the local address printed by Vite. The interface is Persian, while command examples use standard Git syntax.

To type-check and create production assets:

```bash
npm run build
npm run preview
```

The build script runs TypeScript checks and Vite, writing static assets to `dist/`. The preview server is for local inspection, not production hosting.

## Deployment

The repository includes [vercel.json](vercel.json) with the Vite preset, `npm install` for installation, `npm run build` for the build, `dist` as output, and a single-page application rewrite. For troubleshooting and the original deployment instructions, see [README.fa.md](README.fa.md).

## Scope

This is a teaching simulator, not a replacement for Git or a full implementation of its object model. Use a disposable repository when practicing the corresponding commands in a real terminal, especially reset and force-push commands.

Built with React, TypeScript, Vite, and Vazirmatn for [BugCharm](https://www.bugcharm.com).
