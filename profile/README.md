# Zeus Relay

Zeus Relay is an MEV-Boost relay for Ethereum. It is open to every builder, does not filter transactions, and publishes every bid and delivery through a public data API. It runs [helix](https://github.com/gattaca-com/helix).

### Connect

Live on mainnet and on the Hoodi testnet, which already runs Glamsterdam (Gloas).

```
# Mainnet
https://0xa7e593c8bcd1bbda7c45b7c88c7ee0c9c90529d3816b40407046a5ed8a11b252e30a907077e9bc4d3023c4ecacf2ec03@zeusrelay.xyz

# Hoodi
https://0x954b4a7d57af462ee2f1f46332b75fac6e293a1e806188775262bdc85cf7d70609b74a93898f95b510e812aa98b0cf7c@hoodi.zeusrelay.xyz
```

- Validators: add the mainnet URL to MEV-Boost or Commit-Boost. Hoodi needs a [Gloas setup](https://docs.zeusrelay.xyz/#connecting-a-validator). No sign-up.
- Builders: submit to `POST /relay/v1/builder/blocks`, registered or not. On Hoodi, optimistic submissions are available to any builder that posts collateral.
- Data: `/relay/v1/data/bidtraces/builder_blocks_received`, `proposer_payload_delivered` and `validator_registration`, no key needed.

See the [docs](https://docs.zeusrelay.xyz) for the Gloas flow, builder integration, optimistic relaying and policies.

### Contact

- Website: https://zeusrelay.xyz
- Docs: https://docs.zeusrelay.xyz
- X: https://x.com/zeusrelayxyz
- Telegram: https://t.me/zeusrelay
- Email: contact@zeusrelay.xyz
