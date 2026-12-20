# DO Chain mainnet releases

Download the [Linux x86-64 release](https://github.com/Do-Chain/dochaind-releases/releases/tag/v37-evm-fee) for chain ID `Do-Chain`. This repository distributes verified release artifacts. The daemon source is maintained separately.

## Verify the files

Place all five release files in the same directory. Run `sha256sum -c SHA256SUMS` there and check that all four entries report OK. The daemon needs the matching `libwasmvm.x86_64.so` library. The original genesis file is included for verification. Starting a fresh node may require additional historical upgrade files or a compatible snapshot.

## Build provenance

The release manifest records the version, activation height and SHA-256 digest of the archived production source. VCS stamping was disabled at build time. The Git tag here identifies this distribution, not the original source revision.

[DO Chain website](https://www.do-chain.com) · [Chain capabilities](https://www.do-chain.com/capabilities)
