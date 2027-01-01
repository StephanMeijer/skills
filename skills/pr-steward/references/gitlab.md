# GitLab

Read this when the target repository is on GitLab (gitlab.com or self-managed). The steward's rules stay the same; this file replaces every `gh` command and GitHub field. "PR" means merge request. Write merge requests as `!N` and issues as `#N`; on GitLab, `#N` never points to a merge request.

## Commands

- Run `glab` inside the repository, so it picks the right host and expands `:fullpath`. Check access with `glab auth status`. Outside the repository, pass `--hostname` and the URL-encoded project path.
- Prefer `glab api`. `glab mr note` and `glab stack` are experimental and may change.
- Send every text body as JSON from a file: `glab api --method POST <endpoint> --header 'Content-Type: application/json' --input <file>`.
- **Quick actions.** GitLab executes a line that starts with `/` (`/merge`, `/close`, `/approve`) in a comment or description. Never post a line that starts with `/`. Prefix every line of quoted text with `> `, and put commands in code blocks.
- Below, `MR` stands for `projects/:fullpath/merge_requests/<iid>`.

## Read State

- **Open merge requests:** `glab api --paginate "projects/:fullpath/merge_requests?state=opened&per_page=100"`.
- **One merge request:** `glab api MR`. Use `sha` (the head), `diff_refs`, `draft`, `detailed_merge_status`, `has_conflicts`, `head_pipeline`, `source_project_id`, and `target_project_id`.
- **Issues it closes:** `glab api MR/closes_issues`. GitLab closes issues automatically only when the merge request targets the default branch.
- **Threads and comments**, with bot authors marked. Repeat with `after` until `hasNextPage` is false:

```bash
glab api graphql -f p=<group/project> -f n=<iid> -f query='query($p: ID!, $n: String!, $after: String) {
  project(fullPath: $p) { mergeRequest(iid: $n) { diffHeadSha
    discussions(first: 50, after: $after) { pageInfo { hasNextPage endCursor }
      nodes { id resolvable resolved
        notes { nodes { id system body createdAt url author { username bot } } } } } } } }'
```

An unresolved thread has `resolvable: true` and `resolved: false`. Ignore notes with `system: true`. The REST discussion ID is the hex part after `gid://gitlab/Discussion/`. A comment is human when `author.bot` is false and the body lacks the `<!-- pr-steward -->` marker. Some automation runs on ordinary accounts that report `bot: false` (`gitlab-bot` is one); list those in the profile and treat them as bots.

### Merge status

`detailed_merge_status` replaces both `mergeable` and `mergeStateStatus`:

| Value | Do |
|---|---|
| `mergeable` | The merge condition for readiness holds. |
| `conflict`, `need_rebase` | Launch a fix sub-agent in rebase mode. |
| `checking`, `unchecked`, `preparing`, `approvals_syncing` | Not decided yet. Read it again; for conflicts, fall back to `git merge-tree`. |
| `ci_still_running`, `ci_must_pass`, `discussions_not_resolved` | Handle the pipeline or threads as usual. |
| `not_approved`, `requested_changes`, `draft_status`, `merge_request_blocked`, and anything else | Not ready, and a person must act. Record it once as an open question, so the loop can still stop. Never approve, mark as ready, or change a setting to get past it. |

GitLab reports one value at a time, so `mergeable` does not replace the steward's own checks: a project may allow merging with a failed pipeline or open threads.

### CI

- `head_pipeline` must belong to the current head: its `sha` equals the head, or, for a merged results pipeline, is a merge commit with the head as a parent (`glab api projects/:fullpath/repository/commits/<sha>`, `parent_ids`). Otherwise CI for this head is pending.
- A pipeline can live in a fork, so use `head_pipeline.project_id`: `glab api --paginate "projects/<project_id>/pipelines/<id>/jobs?per_page=100"`. Read child pipelines through `pipelines/<id>/bridges`. A job's log is at `projects/<project_id>/jobs/<job_id>/trace`.
- A failed job with `allow_failure: true` does not block. A `manual` job that is allowed to fail counts as skipped; never start one. A pipeline with status `manual` is blocked on a person.
- No pipeline is fine only when the project has no CI for merge requests; note that in the profile.
- **The single flaky rerun** replaces `gh run rerun --failed`: `glab api --method POST projects/<project_id>/jobs/<job_id>/retry`, orchestrator only, for that failed job only. Do not retry the whole pipeline; that also restarts cancelled jobs.

## Review

GitLab has no review object with a commit ID, so a review is a set of threads plus one summary comment.

1. Read the code with `git fetch origin merge-requests/<iid>/head:refs/review/pr-<iid>`.
2. Just before posting, read `sha` and `diff_refs` again. If the head moved, review the new range first.
3. Post each in-scope finding as a thread: `POST MR/discussions`. Do not use draft notes: publishing them in bulk also publishes drafts the user wrote.

   ```json
   {"body": "...\n\n<!-- pr-steward -->",
    "position": {"position_type": "text", "base_sha": "...", "start_sha": "...", "head_sha": "...",
                 "old_path": "src/a.rs", "new_path": "src/a.rs", "new_line": 42}}
   ```

   The three SHAs come from `diff_refs`. Use `new_line` for an added line, `old_line` for a removed line, and both for an unchanged line. Always send both paths; they differ after a rename. Check that the returned note has type `DiffNote` and the expected position.
4. Post the summary **last**, with `POST MR/notes`, also when there are no findings. End it with these two lines:

   ```text
   <!-- pr-steward-review: <full head SHA> -->
   <!-- pr-steward -->
   ```

The last reviewed head is the SHA in the newest such summary written by the steward's own account (`glab api user`). Ignore the marker in anyone else's comment. Threads without a summary mean the review was interrupted: read them, post only what is missing, then post the summary.

## Reply and Resolve

- **Reply in a thread:** `POST MR/discussions/<discussion_id>/notes`.
- **Resolve:** `glab api --method PUT "MR/discussions/<discussion_id>?resolved=true"`, then read the thread back.
- **Top-level comment:** `POST MR/notes`. It cannot be resolved, so it never blocks the merge. `glab mr note create` and `POST MR/discussions` open a thread instead. Answer a human comment that is not resolvable with a top-level comment that quotes it.

## Fix and Rebase

- Rebase locally and push with the lease, as in the fix brief. Do not use `glab mr rebase`: it rebases on the server, which skips the local gate and the lease.
- When `source_project_id` differs from `target_project_id`, the branch is in a fork. Push there only when `allow_collaboration` is true; otherwise report `blocked`.
- Retarget with `glab mr update <iid> --target-branch <branch>`. GitLab often does this itself when a lower merge request merges, so read `target_branch` first. Stacks are ordinary merge requests that target each other's branches; ignore the `gh stack` steps.
- To add `Closes #N`, read the current description, append the line, and write it back with `glab mr update <iid> --description-file <file>`. Confirm with `closes_issues`.

## Follow-Up Issues

The `github-issue` skill does not apply. Use these instead:

- **Search:** `glab issue list --all --search "<keywords>"`.
- **Create:** `glab issue create --title "<title>" --description-file <file> --yes`. Cite the merge request as `!N`. Use labels the project already has instead of an issue type.
- **Relate:** `glab api --method POST projects/:fullpath/issues/<new>/links -f target_project_id=<id> -f target_issue_iid=<closing issue> -f link_type=is_blocked_by`. Use `relates_to` when nothing blocks. Blocking links need a paid tier; if refused, use `relates_to` and state the blocker in the body. Read the links back with a GET on the same endpoint.

## Merge

With automerge on, the merge sub-agent follows this section. It replaces the commands in the `merge-pull-request` skill, which is GitHub only; that skill's one-entry-per-change rule and cleanup guards still apply.

1. Read the project: `glab api projects/:fullpath`. Use `merge_method`, `squash_option`, and `merge_trains_enabled`. With merge trains on, do not merge: merging directly skips the train. Ask the user as an open question.
2. Read the merge request again. It must still be ready at the pinned head.
3. Merge, and write the messages yourself so a project template cannot repeat a Conventional Commit subject:

   ```bash
   # Squash: one change, unless squash_option is "never"
   glab mr merge <iid> --sha <head> --auto-merge=false --yes --squash --squash-message "<type>(<scope>): <description>"
   # Keep the branch commits, unless squash_option is "always"
   glab mr merge <iid> --sha <head> --auto-merge=false --yes
   ```

   When `merge_method` is `merge` or `rebase_merge`, GitLab also creates a merge commit: add `--message "Merge branch '<source>' into '<target>'"`. With `ff` there is none. Never pass `--rebase` (it changes the reviewed head), `--skip-ci`, or `--remove-source-branch`.
4. Confirm that `state` is `merged`, and check the new commits on the target branch.
5. Clean up with the skill's guards, read through GitLab: the source is not a fork, the branch is not the default or protected (`projects/:fullpath/repository/branches/<url-encoded branch>`), no open merge request uses it as source or target, and its remote tip is still the merged head. GitLab may already have deleted it, when the project or the author chose that.
