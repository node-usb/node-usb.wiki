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
rm -rf node_modules
npm i
```

## Test

Have a compatible physical test device set up and connected to the local machine. ([Details](https://github.com/node-usb/node-usb-test-firmware))

```bash
npm run full-test
```

## Commit

Ensure all local changes are are committed to the main branch

## Tag & Push

Use the `package.json` version number with a `v` prefix in the format `vX.X.X` (e.g. v1.6.5)

```bash
git tag <tagname>
git push --atomic origin master <tagname>
```

## Prebuilds

When a tag is pushed, the GH actions system will automatically create the following prebuilt binaries for the [release](https://github.com/tessel/node-usb/releases):

- Windows 32 [usb-v2.0.0-alpha.1-napi-v4-win32-ia32.tar.gz]
- Windows 64 [usb-v2.0.0-alpha.1-napi-v4-win32-x64.tar.gz]
- Darwin 64 (Apple Intel) [usb-v2.0.0-alpha.1-napi-v4-darwin-x64.tar.gz]
- Linux 64 [usb-v2.0.0-alpha.1-napi-v4-linux-x64.tar.gz]

Before publishing, manually create the rest and upload them to the release:

- Darwin Arm64 (Apple M1) [usb-<tagname>-napi-v4-darwin-arm64.tar.gz]
- Linux 32 [usb-v2.0.0-alpha.1-napi-v4-linux-ia32.tar.gz]
- Linux Arm (RPi 32) [usb-v2.0.0-alpha.1-napi-v4-linux-arm.tar.gz]
- Linux Arm64 (RPi 64) [usb-v2.0.0-alpha.1-napi-v4-linux-arm64.tar.gz]

### Prebuild Steps

On the target system, follow the release steps above:

- Checkout
- Build
- Test

Then prebuild locally

```bash
rm -rf prebuilds
npm run prebuild
```

### RPi Notes

Rob's test RPis are accessible using ssh

```bash
ssh pi@rpi.local
ssh pi@rpi64.local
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
