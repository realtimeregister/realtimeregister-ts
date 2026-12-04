## Commit guidelines
We follow the conventional commit guidelines as specified by [Angular](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#commit).
For `scope` you have to use a scope that is relevant to the project and changes you've done. For example: 
- Changed something in the `Brand` type? Use `Brand` as the scope.
- Changed something in the `BrandApi` resource? Use `BrandApi` as the scope.
- etc.


Commits **must** follow these guidelines in order for `release-please` to create proper automated releases.
Furthermore, this format allows for easier to read commit history. Commits are evaluated by
[release-please](https://github.com/googleapis/release-please#how-should-i-write-my-commits) to determine the next version. This means that:
- `feat:` would be associated with a `minor` release;
- `fix:` would be associated with a `patch` release;
- If `BREAKING CHANGE` is included in the commit message (or `!` is added after the type/scope), a `major` release will be triggered;
- etc.

If your commit closes/fixes any issues, please mention them in the footer of your commit message.

## Publishing a release
Releases are managed automatically by `release-please`. This means that the `"version"` inside the `package.json`
file and the `CHANGELOG.md` should **never** be updated manually as the version management is done by `release-please`.

Every push (merged PR) to the `main` branch triggers `release-please`, which opens or updates a release pull request containing
the version bump and changelog for all releasable commits since the last release. Merging that release pull request creates
the GitHub release and tag, and publishes the package to npm.
