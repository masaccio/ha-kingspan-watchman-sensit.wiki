# Install Dev branch
HACS ZIP releases cannot use branches, so manual installation is required; the manifest contains version and requirements.

## Installation

Change `BRANCH="main"` to your desired branch (`main`, `staging`, etc.), then run:

```bash
BRANCH="main"
mkdir -p /tmp/ha-kingspan-watchman-sensit-extract
curl -L -f -o /tmp/ha-kingspan-watchman-sensit "https://github.com/masaccio/ha-kingspan-watchman-sensit/archive/refs/heads/$BRANCH.zip"
unzip -q /tmp/ha-kingspan-watchman-sensit -d /tmp/ha-kingspan-watchman-sensit-extract
SOURCE=$(find /tmp/ha-kingspan-watchman-sensit-extract -name kingspan_watchman_sensit -type d)
rm -rf config/custom_components/kingspan_watchman_sensit
cp -r "$SOURCE" config/custom_components/kingspan_watchman_sensit
rm -rf /tmp/ha-kingspan-watchman-sensit /tmp/ha-kingspan-watchman-sensit-extract
```

## Verify

```bash
cat config/custom_components/kingspan_watchman_sensit/manifest.json
```

Now restart Home Assistant, either from the front-end or using `ha core restart`.