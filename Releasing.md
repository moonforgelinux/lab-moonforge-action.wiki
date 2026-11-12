# Releasing

A release is a `vX.Y.Z` tag on `main`. Pushing the tag runs `.github/workflows/release.yml`, which publishes the images. The version also lives in a few files, so a bump commit must land on `main` first, then the tag goes on top of it.

The order matters. The tag must hold an `action.yml` that names the image the same tag publishes. If you tag first, users of `@vX.Y.Z` get the image of the previous version.

## 1. Pick the version

Every commit carries a `Change-type:` trailer. List the ones since the last tag:

```sh
git fetch origin --tags
last=$(git describe --tags --abbrev=0 origin/main)
git log --format='%h %s%n%b' "$last"..origin/main | grep -E '^[0-9a-f]{7} |Change-type:'
```

The highest one wins:

| Highest Change-type | Bump | Example |
|---|---|---|
| `major` | X | 0.2.0 -> 1.0.0 |
| `minor` | Y | 0.2.0 -> 0.3.0 |
| `patch` | Z | 0.2.0 -> 0.2.1 |

Dependabot commits have no trailer. Count them as `patch`.

## 2. Make the bump commit

Change the old version to the new one in these files:

| File | What |
|---|---|
| `lab_action/__init__.py` | `__version__ = "X.Y.Z"` |
| `action.yml` | `image: 'docker://ghcr.io/moonforgelinux/lab-moonforge-action:X.Y.Z'` |
| `robot/action.yml` | `image: 'docker://ghcr.io/moonforgelinux/lab-moonforge-action:X.Y.Z-robot'` |
| `README.md` | every `@vX.Y.Z` in the examples |

This finds them all:

```sh
old=${last#v}                   # from step 1, e.g. 0.2.0
git grep -n "$old" -- . ':!.github'
```

`tests/test_action_yml.py` checks that both action files match `__version__`, so a partial bump fails CI.

Commit it on its own branch:

```sh
git switch -c release-vX.Y.Z origin/main
# edit the files
./.github/scripts/run-all-sanatizers
python -m pytest -q
git commit -a
```

Message, for example:

```
action: Bump the version to X.Y.Z

For <the main change in this release>.

The action files name the images the vX.Y.Z tag publishes, so this
lands before the tag.

Change-type: patch
```

Open a PR and merge it.

## 3. Tag

Tag the merge commit soon after the merge. Until the tag exists, `main` names an image that is not published yet.

```sh
git switch main
git pull --ff-only origin main
git log -1 --oneline            # must be the bump commit
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
```

## 4. Check the Release workflow

Watch it in the Actions tab. It runs three jobs:

- `build`: one image per architecture, amd64 and arm64.
- `merge`: joins them and pushes `X.Y.Z` and `X.Y`.
- `robot`: builds `Dockerfile.robot` on top and pushes `X.Y.Z-robot` and `X.Y-robot`. amd64 only.

Then check the images exist:

```sh
docker buildx imagetools inspect ghcr.io/moonforgelinux/lab-moonforge-action:X.Y.Z
docker buildx imagetools inspect ghcr.io/moonforgelinux/lab-moonforge-action:X.Y.Z-robot
```

If a job fails for a flaky reason, re-run it from the Actions tab. If the fix needs a code change, do not move the tag. Fix it on `main` and release `X.Y.Z+1`.

## 5. Write the GitHub release

The workflow only publishes images. The release page is manual:

1. Releases -> Draft a new release.
2. Pick the `vX.Y.Z` tag.
3. Press "Generate release notes" and trim them to what users care about.
4. Publish.

Or with `gh`:

```sh
gh release create vX.Y.Z --generate-notes --title vX.Y.Z
```

## 6. Update the users

Bump `@vX.Y.Z` where the action is used, for example in the meta-moonforge workflows.
