# Expo iOS build without a Mac

A plain Expo app that builds and tests for iOS from Windows or Linux with [XenoBox](https://xenobox.dev/?ref=gh-expo-ios-without-mac). The app itself is what the Expo generator makes; nothing in it is specific to box.

## One line

```bash
box screenshot --platform ios out.png
```

No EAS account and no Mac: box builds the iOS app on a real Mac and returns a screenshot of it running in the simulator.

## Try it

```bash
curl -fsSL https://xenobox.dev/install.sh | sh   # Windows and other installs: docs.xenobox.dev
box login                                       # GitHub sign-in
git clone https://github.com/Xeno-CI/expo-ios-without-mac && cd expo-ios-without-mac
box build --platform ios
```

box sends the folder to a real Mac, builds it and returns the log, test results with file and line, and screenshots. Jobs bill the GitHub organization's prepaid balance at $0.025 a minute, by the second; top-ups start at $5 and there is no free credit ([pricing](https://docs.xenobox.dev/reference/pricing)).

## GitHub Actions on a box Mac

[`.github/workflows/ios.yml`](.github/workflows/ios.yml) is an ordinary macOS workflow. The only box part is:

```yaml
runs-on: xenobox
```

Install the [XenoBox GitHub App](https://github.com/apps/xenobox-dev/installations/new) on the GitHub organization that owns the repository and top up its balance on [xenobox.dev/usage](https://xenobox.dev/usage) ([guide](https://docs.xenobox.dev/ios/mac-runner)). The workflow starts only by hand, so forks do not queue jobs.

## More

- [Guide: Expo iOS without a Mac](https://docs.xenobox.dev/guides/expo-ios-without-eas)
- [All examples](https://github.com/Xeno-CI/box-examples)
- [Agent plugins and MCP server](https://github.com/Xeno-CI/box-cli)

MIT licensed.
