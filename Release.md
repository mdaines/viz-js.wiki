This page documents the process of releasing the @viz-js/viz package. The commands are meant to be run on a local checkout of the repository.

## Checkout default branch

```
git switch v3
git pull
```

## Bump package version

```
npm version minor --workspace packages/viz
```

Note the version for later steps.

## Verify that locked dependencies didn't change

Only the `packages/viz` version should change. Dependencies should be updated separately.

```
git diff package-lock.json
```

## Review the changelog for this version and edit if necessary

## Update the changelog heading for this release

Use the version number of this release instead of "Unreleased"

## Create release branch

Where `X-Y-Z` is the version spelled with hyphens instead of periods:

```
git switch -c viz-prepare-release-X-Y-Z
```

## Create release commit

Where `X.Y.Z` is the version:

```
git add package-lock.json packages/viz/package.json packages/viz/CHANGELOG.md
git commit -m "Release @viz-js/viz X.Y.Z"
```

## Push release branch

```
git push --set-upstream origin HEAD
```

## Create a PR for the release branch and merge it to the default branch

## Run the "Publish viz" workflow on the default branch

Verify that the workflow will use the release commit.

## Prepare for development work on the next version

Set the version to be the next minor version, plus the "dev" label.

In `packages/viz/package.json`, where `X.Y.Z` is the next minor version:

```
"version": "X.Y.Z-dev"
```

Add the "Unreleased" header to the changelog.

Run `npm install` at the project root.

```
npm install
```

Create a PR and merge these changes to the default branch.

```
git switch -c viz-prepare-dev-X-Y-Z
git add package-lock.json packages/viz/package.json packages/viz/CHANGELOG.md
git commit -m "Prepare for development"
```

## Update packages that depend on this package to the just-released version

## If the API documentation changed, publish the website
