# Releases

In terms of versioning, `bevy-butler` will try to follow Bevy as closely as possible. We intend to remain in `0.x` until Bevy finally enters `1.0`. The minor version will only change in two cases:
1. Bevy's minor version updates (`0.15` -> `0.16`)
2. A major syntax improvement is introduced that is backwards incompatible

I try to group multiple changes into a patch and release them at the end of a dev day.

# Pre-releases

Every push/merge to `main` will be automatically published to crates.io as an alpha prerelease version. For example, if the current version is `0.5.2` and a change is pushed to `main`, it will be available at `0.5.3-alpha.1`. The next change will be at `0.5.3-alpha.2`, and so on.

These releases carry no promises or guarantees of compatibility or stability. Only full `x.y.z` releases promise Semver compatibility.