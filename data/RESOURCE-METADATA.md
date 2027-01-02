# ROM hack resources

Each ROM hack may have a `resources.json` alongside its `downloads.json`. Files approved for publication belong in that game's `resources/` directory. The manifest contains the matching `gameId` and a `resources` array. An empty array means no resources are configured.

Each entry has a unique lowercase, hyphen-separated `id`, a `title`, an optional `description`, a `fileName`, a `path` equal to `resources/` followed by that filename, and a lowercase `type`: `txt`, `md`, `pdf`, `docx`, `xlsx`, or `dsv` (a game-save file). The filename must start with an ASCII letter or digit and use only ASCII letters, digits, spaces, underscores, parentheses, hyphens, and periods; its extension must match the type. Paths cannot contain subdirectories, URLs, or encoded characters. Titles are limited to 200 characters, descriptions to 1000, and filenames to 180.

Manifests and files require manual review before publication. Extensions do not establish file contents or safety. Resource entries must reference files that actually exist in the same game's `resources/` directory.
