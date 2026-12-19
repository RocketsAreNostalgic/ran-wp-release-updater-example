# RAN WP Release Updater Example

## Critical: nothing from a local machine goes public

Treat everything on GitHub as public: PR and issue titles and bodies, comments, reviews, commit
messages, branch names, release notes, source, and docs. Editing a post doesn't remove the old text.

- **Never include** a real path from your machine (`/Users/...`, `/home/<name>/...`, `C:\...`,
  `file://...`, a worktree, or a temporary folder), a computer or login name (GitHub usernames are
  fine), a local site's name or URL (plain `localhost` is fine), or a link that only opens on one
  machine (`t3-thread://...`). This includes pasted commands, test output, and screenshots.
- **Write instead** a path inside the repository, or `/path/to/ran-wp-release-updater-example` if it has to be absolute.
  To link to a file, use its full `https://github.com/...` address at a commit.
- **Check before you commit or post.** Search the exact text for your home folder, login name, and
  local site names, then run this on it:

    ```sh
    grep -nE '/Users/|/home/|file://|t3-thread:|Local( |%20)Sites|/private/tmp|/var/folders|[A-Za-z]:\\|\.local([^[:alnum:]_-]|$)'
    ```

    Don't go ahead until every match is gone or is a made-up example. Reviewers check the PR's title,
    body, comments, and commit messages as well as the diff.

- **If something is already public,** edit the post, or fix the file in a new commit. Never rewrite
  pushed history. Then tell the owner. Pass this rule on to every agent you brief.

## Guidance

This public developer demo follows the RAN `wordpress-plugin` quality profile.

- Require PHP `>=8.4 <8.6` and WordPress `>=7.0`.
- Keep the plugin intentionally small: one root entrypoint, no controllers,
  settings, assets, or updater wrapper.
- Register `rocketsarenostalgic/wp-release-updater` at top level before `plugins_loaded`.
  Registration is passive; never add an installer, HTTP request, or manual offer.
- `composer check` and `pnpm check` are the local quality gates.
- Release Please solely owns the plugin-header/package/README version, tag,
  changelog, and GitHub Release. A release is not WordPress.org publication or
  deployment.
- The ZIP builder is deterministic and only packages its explicit runtime
  allowlist plus Composer's no-dev vendor tree. Do not publish from a script.

Keep all committed material suitable for public disclosure. Credentials must
never enter source, tests, archives, URLs, diagnostics, or manifests.
