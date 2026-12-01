# Expo iOS build without a Mac

A plain Expo app that builds and tests for iOS from Windows or Linux with [box](https://xenoci.com/?ref=gh-expo-ios-without-mac). The app itself is what the Expo generator makes; nothing in it is specific to box.

## One line

```bash
box screenshot --platform ios out.png
```

No EAS account and no Mac: box builds the iOS app on a real Mac and returns a screenshot of it running in the simulator.

## Try it

```bash
curl -fsSL https://xenoci.com/install.sh | sh   # Windows and other installs: docs.xenoci.com
box login                                       # GitHub sign-in
git clone https://github.com/Xeno-CI/expo-ios-without-mac && cd expo-ios-without-mac
box build --platform ios
```

box sends the folder to a real Mac, builds it and returns the log, test results with file and line, and screenshots. Your first GitHub sign-in adds $10 of credit, valid for 1 year. iOS time is $0.05 per started minute ([pricing](https://docs.xenoci.com/reference/pricing)).

## GitHub Actions on a box Mac

[`.github/workflows/ios.yml`](.github/workflows/ios.yml) is an ordinary macOS workflow. The only box part is:

```yaml
runs-on: xenoci
```

Connect once with `box ci connect --personal` or `box ci connect --org` ([guide](https://docs.xenoci.com/ci/github)). The workflow starts only by hand, so forks do not queue jobs.

## More

- [Guide: Expo iOS without a Mac](https://docs.xenoci.com/guides/expo-ios-without-eas)
- [All examples](https://github.com/Xeno-CI/box-examples)
- [Agent plugins and MCP server](https://github.com/Xeno-CI/box-cli)

MIT licensed.
