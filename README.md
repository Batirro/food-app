# FoodApp — Releases & Packages

This repository is used exclusively for distributing pre-built **FoodApp** application packages.

Releases are published on minor/major version tags (`vX.Y.0`, e.g. `v1.1.0`).

## Android App (GitHub Releases)

Each release (`vX.Y.0`) contains:
- `food-app-<X.Y.0>.apk` — signed Android app
- `food-app-<X.Y.0>.apk.sha256` — SHA-256 checksum for the APK

### Verifying the Checksum

```sh
sha256sum -c food-app-<X.Y.0>.apk.sha256
# or on macOS:
shasum -a 256 -c food-app-<X.Y.0>.apk.sha256
```

## iOS App (GitHub Releases & SideStore)

Each release (`vX.Y.0`) contains:
- `food-app-<X.Y.0>.ipa` — unsigned iOS app (re-signed automatically by SideStore using your Apple ID)
- `food-app-<X.Y.0>.ipa.sha256` — SHA-256 checksum for the IPA

### Automatic Updates via SideStore

Add the FoodApp source once in **SideStore → Sources → +**:

```text
https://raw.githubusercontent.com/batirro/<REPO>/sidestore/source.json
```

Or open the direct SideStore link on your iPhone:

```text
sidestore://source?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbatirro%2F<REPO>%2Fsidestore%2Fsource.json
```

Whenever a new `vX.Y.0` release is published, `source.json` on the `sidestore` branch updates automatically and SideStore will offer the **Update** button while keeping your app data and server settings intact.

### Verifying the Checksum

```sh
sha256sum -c food-app-<X.Y.0>.ipa.sha256
# or on macOS:
shasum -a 256 -c food-app-<X.Y.0>.ipa.sha256
```

## Server Image (GHCR)

A multi-architecture Docker image (`linux/arm64`, `linux/amd64`) is published on GitHub Container Registry:

- `ghcr.io/batirro/food-app-server:latest`
- `ghcr.io/batirro/food-app-server:<X.Y.0>`

Usage example:
```sh
docker pull ghcr.io/batirro/food-app-server:latest
```

```yaml
services:
  food-app-server:
    image: ghcr.io/batirro/food-app-server:latest
    container_name: food-app-server
    ports:
      - "8080:8080"
    environment:
      PORT: "8080"
      HOST: "0.0.0.0"
      DB_PATH: "/data/foodapp.db"
    volumes:
      - ./server-data:/data
    restart: unless-stopped
```
