---
name: git-lfs
description: Keep big and binary files out of Git history by storing them with Git LFS. Spots large or binary files before they are committed, installs and enables git-lfs when it is missing, tracks the right patterns in .gitattributes, converts files already committed, and verifies that LFS holds pointers rather than blobs. Use when adding or committing images, video, audio, archives, PDFs, design files, models, datasets, or any file over about 1 MB; when a push is rejected for file size; when a clone is slow or a repository is bloated; or when asked to set up, install, or migrate to Git LFS. Do not use for build output, dependencies, or secrets, which do not belong in Git at all.
license: MIT
---

# Git LFS

Git stores every version of every file forever, and every clone downloads them all. A 20 MB image changed ten times costs every developer 200 MB, for good. Git LFS commits a small pointer instead and keeps the file itself on the LFS server, fetched only for the checkout that needs it. Steer big and binary files into LFS before they land; removing them from history later means rewriting it.

## Decide What Goes Where

| File | Where it belongs |
|---|---|
| Binary file of about 1 MB or more: images, video, audio, archives, PDFs, design files (`.psd`, `.fig`, `.sketch`, `.blend`), office documents, models, datasets | Git LFS |
| Binary file edited repeatedly, at any size | Git LFS |
| Any file over 50 MB | Git LFS; GitHub warns at 50 MB and rejects files over 100 MB in plain Git |
| Small binary that rarely changes: icons, favicons, small fonts | Plain Git; LFS would make every cloner install it for nothing |
| Text, even large: source, SVG, JSON, CSV that is read in diffs, lockfiles | Plain Git; it diffs and compresses well |
| Build output, `node_modules`, caches, generated files | Neither: `.gitignore` |
| Secrets, credentials, `.env` | Neither: never commit; use the project's secret store |
| Datasets or models of many gigabytes, or changing daily | Ask: DVC, object storage, or the Hugging Face Hub usually fit better than LFS quota |

LFS storage and bandwidth count against the host's quota (GitHub, GitLab, Forgejo, and Codeberg all support LFS). Check the plan before moving gigabytes.

## Spot Big Files

Before committing, check what is staged:

```bash
git diff --cached --name-only -z | xargs -0 -r du -k -- 2>/dev/null | sort -rn | head -20
git diff --cached --numstat | grep '^-'   # binary files show "-" for line counts
```

In an existing repository, find what is already bloating history and the current tree:

```bash
git lfs migrate info --everything --top=20 --above=1MB
find . -path ./.git -prune -o -type f -size +1M -print
```

When a staged file belongs in LFS and is not tracked (`git check-attr filter -- <path>` does not print `lfs`), stop and track it before committing.

## Install Git LFS

Check first: `git lfs version`. If that fails, install it with the system's package manager:

| System | Command |
|---|---|
| Debian, Ubuntu | `sudo apt install git-lfs` |
| Fedora, RHEL | `sudo dnf install git-lfs` |
| Arch | `sudo pacman -S git-lfs` |
| openSUSE | `sudo zypper install git-lfs` |
| Alpine | `sudo apk add git-lfs` |
| macOS | `brew install git-lfs` |
| Windows | Included with Git for Windows; otherwise `winget install GitHub.GitLFS` |
| Anything else | Binary release from https://git-lfs.com, then run its `install.sh` |

A command that needs `sudo` and a password the agent cannot give: hand the user the exact command and wait. Never install from an unofficial source.

Then enable it once per user, which writes the LFS filters to `~/.gitconfig`:

```bash
git lfs install
git config --get filter.lfs.process   # expect: git-lfs filter-process
```

Run `git lfs install` inside each repository too; it adds the `pre-push`, `post-checkout`, `post-commit`, and `post-merge` hooks that upload and lock files. When the repository already manages hooks (Husky, lefthook, pre-commit, `core.hooksPath`), it refuses to overwrite them: add the matching `git lfs <hook> "$@"` line to each of those four hooks instead, and keep `pre-push` working, or pushes will skip uploading LFS objects.

## Track Files

```bash
git lfs track "*.psd" "*.mp4"
git lfs track "assets/videos/**"
git add .gitattributes
```

This writes lines like `*.psd filter=lfs diff=lfs merge=lfs -text` to `.gitattributes`. Commit `.gitattributes` in the same commit as, or before, the first tracked file. Track by extension or folder, never by single file name, so the next file of that kind is covered too. For files only one person can sensibly edit at a time, such as design files, add `--lockable` and use `git lfs lock <path>` before editing.

## Convert Files Already Committed

Tracking a pattern does not convert files already in Git. Pick one way:

- **Keep history, convert from now on**: `git add --renormalize .` after tracking, then commit. Old commits keep the blobs; the repository stops growing.
- **Without rewriting, for specific paths**: `git lfs migrate import --no-rewrite -m "<message>" <paths>`, which adds one commit.
- **Rewrite history** to drop the blobs everywhere: `git lfs migrate import --everything --include="*.psd,*.mp4"` or `--above=1MB`. This changes every commit hash and needs a force push, so ask the user first, and tell them every collaborator must re-clone or hard-reset, and that open pull requests need rebasing. Never rewrite a shared branch unasked.

A push rejected for size because the file is already in a local commit: run `git lfs migrate import --include="<path>"` without `--everything`. By default it rewrites only the current branch's commits that are not on any remote, so nothing shared changes, and the push then goes through without force.

## Verify

```bash
git lfs ls-files                      # the file is listed
git lfs status
git show HEAD:<path> | head -3        # a pointer: "version https://git-lfs.github.com/spec/v1"
git lfs fsck --pointers               # no big file slipped in as a plain blob
```

After pushing, `git lfs ls-files` on a fresh clone shows `*` (downloaded) for each file. A file listed as a pointer text in the working tree means LFS was not installed when it was checked out: run `git lfs install` and `git lfs pull`.

## Work With LFS Repositories

- **CI**: fetch LFS files only where needed. GitHub Actions: `actions/checkout` with `lfs: true`; cache them when the workflow runs often, because LFS bandwidth counts against quota.
- **Partial download**: `GIT_LFS_SKIP_SMUDGE=1 git clone <url>`, then `git lfs pull --include="<paths>"`.
- **Containers**: exclude LFS-heavy folders in `.dockerignore` unless the image needs them, and make sure the build context holds the real files, not pointers.
- **Docs**: when a repository starts using LFS, add one line to its README or CONTRIBUTING that contributors need `git lfs install`.

## Report

Say which files went to LFS and why, the patterns added to `.gitattributes`, whether git-lfs had to be installed and how, whether history was rewritten (and that it needs a force push and re-clones), anything left in plain Git or ignored on purpose, and the verification commands run with their results.
