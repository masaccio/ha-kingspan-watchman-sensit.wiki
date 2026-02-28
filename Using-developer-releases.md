# Install Dev branch
HACS ZIP releases cannot use branches, so manual installation is required; the manifest contains version and requirements.

## Installation

Change `BRANCH="v4.0"` to your desired branch (`main`, `staging`, etc.), then run:

```bash
BRANCH="v4.0"
curl -L -f -o /tmp/ha-kingspan-watchman-sensit "https://github.com/masaccio/ha-kingspan-watchman-sensit/archive/refs/heads/$BRANCH.zip"
mkdir -p /tmp/ha-kingspan-watchman-sensit-extract
unzip -q /tmp/ha-kingspan-watchman-sensit -d /tmp/ha-kingspan-watchman-sensit-extract
mkdir -p config/custom_components
SOURCE=$(find /tmp/ha-kingspan-watchman-sensit-extract -name ha-kingspan-watchman-sensit -type d)
rm -rf config/custom_components/ha-kingspan-watchman-sensit
cp -r "$SOURCE" config/custom_components/ha-kingspan-watchman-sensit
rm -rf /tmp/ha-kingspan-watchman-sensit /tmp/ha-kingspan-watchman-sensit-extract
```

## Verify

```bash
cat config/custom_components/ha-kingspan-watchman-sensit/manifest.json
```

Now restart Home Assistant.