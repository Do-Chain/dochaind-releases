# Do-Chain mainnet releases

[Download v38-expanded-mfa for Linux x86-64](https://github.com/Do-Chain/dochaind-releases/releases/tag/v38-expanded-mfa). Do-Chain activated v38 at [block 12,051,622](https://www.do-chain.com/lcd/cosmos/upgrade/v1beta1/applied_plan/v38-expanded-mfa).

## Verify the download

Download `dochaind`, `libwasmvm.x86_64.so`, `idgen`, `genesis.json`, `release.json` and `SHA256SUMS` into the same directory. Run `sha256sum -c SHA256SUMS` and check that all five entries report `OK`.

The daemon requires the matching Wasm library. Use a verified v38 snapshot when setting up a new node. Validator signing requires separate admission.

## Build provenance

[The release manifest](./release.json) records the build inputs and checksums. The build disabled VCS stamping. The Git tag identifies the distribution. The daemon source is maintained separately.

[Previous v37 release](https://github.com/Do-Chain/dochaind-releases/releases/tag/v37-evm-fee) | [Do-Chain website](https://www.do-chain.com) | [Chain capabilities](https://www.do-chain.com/capabilities)
