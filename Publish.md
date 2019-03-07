# 1. build

```bash
$ yarn clean
$ yarn build
$ yarn bundle
```
# 2. release to npm

### prerelease

semver keywords: `premajor`, `preminor`, `prepatch`, or `prerelease`

```bash
$ lerna version {semver-keyword} --no-changelog --no-git-tag-version
# approve version
$ lerna publish from-package --npm-tag pre
```

### release

semver keywords: `major`, `minor`, `patch`

```bash
$ lerna version {semver-keyword}
# approve version
$ lerna publish from-package
```


