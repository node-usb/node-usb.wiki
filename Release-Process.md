## Checkout the main branch

```bash
git checkout master
git pull
git submodule update --init
```

## Version

Bump the `package.json` version number as appropriate.

## Build

Build the package locally and audit any dependencies to produce an up-to-date `package-lock.json`

```bash
rm -rf node_modules prebuilds
npm i
npm run prebuild
```

## Test

Have a compatible physical test device set up and connected to the local machine. ([Details](https://github.com/node-usb/node-usb-test-firmware))

```bash
npm run full-test
```

## Changelog

Update the [CHANGELOG file](https://github.com/node-usb/node-usb/blob/master/CHANGELOG.md) to reflect all changes in this release

## Commit

Ensure all local changes are staged and committed (and not pushed) to the main branch.

Use the `package.json` version number with a `v` prefix in the format `vX.X.X` (e.g. v1.6.5) for the message.

## Tag & Push

Using the version with a `v` prefix as above for the tagname:

```bash
git tag <tagname>
git push --atomic origin master <tagname>
```

## Prebuilds

When a tag is pushed, the GH actions system will automatically create prebuildify binaries for the [release](https://github.com/node-usb/node-usb/releases)

Once the [Github action](https://github.com/node-usb/node-usb/actions) has completed, download these binaries by running:

```bash
rm -rf prebuilds
npm run prebuild-download
```

## Publish

To undertake a normal (latest) npm publish run:

```bash
npm publish
```

To specify a tag (e.g, testing, alpha) use:

```bash
npm publish --tag <tagname>
```
