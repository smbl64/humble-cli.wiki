> [!IMPORTANT]
> This requires Linux, macOS or WSL, not plain Windows.

To download all your bundles, you can mix `list` and `download` commands:

```sh
humble-cli list --field key | xargs -n 1 humble-cli download
```

In case of failures (e.g. due to network errors), you can run this command again. Any file that is already downloaded will be skipped.

Similarly, you can mix the `list` and `details` commands to get the details for all bundles:

```sh
humble-cli list --field key | xargs -n 1 humble-cli details
```