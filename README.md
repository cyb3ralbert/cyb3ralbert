# Hi, I’m Gene.

I build software, review open-source code, and make music as Acidkit. I work mostly with Linux, Kubernetes, Go, and Python.

I care about **self-custody**. I build tools that let people keep control of their own keys and infrastructure.

[▶ Breaking a Bad Code on SoundCloud](https://soundcloud.com/acidkit-25/breaking-a-bad-code)

Some of my tracks sound like what it feels like to write code.

## Open-source contributions

I contribute small patches to Bitcoin Core and sign my commits with a hardware device. [My Bitcoin Core pull requests](https://github.com/bitcoin/bitcoin/pulls?q=author%3Acyb3ralbert).

### Selected Bitcoin Core reviews

- [#36962 · Wallet fee bumping](https://github.com/bitcoin/bitcoin/pull/36962#issuecomment-7187720352) — suggested extending the regression test to cover `psbtbumpfee`. That coverage landed in the merged PR.
- [#36105 · Windows command wrapper](https://github.com/bitcoin/bitcoin/pull/36105#issuecomment-5930586612) — recommended dropping a workaround for a retired Windows runtime and verified the revised patch on Linux and Windows.
- [#36909 · Witness stack benchmarks](https://github.com/bitcoin/bitcoin/pull/36909#issuecomment-7479669793) — sampled 32 Bitcoin mainnet blocks. In that sample, 86% of non-empty witness stacks held just one or two items, putting the benchmark in context.

### Post-quantum research

I’m studying what it would take to make Litecoin more resilient to quantum attacks. For [Litecoin Core #1179](https://github.com/litecoin-project/litecoin/pull/1179#issuecomment-7725140344), I benchmarked Schnorr, ML-DSA-44, and a hybrid of the two on regtest. In the same transaction setup, the hybrid took 1,097 vB, compared with 154 vB for Schnorr alone.

## Selected projects

- [chapter-zero](https://github.com/cyb3ralbert/chapter-zero) — provision the four Debian machines for Kubernetes The Hard Way on a host you already have, using KVM and cloud-init.
- [trezor-totp](https://github.com/cyb3ralbert/trezor-totp) — encrypt TOTP secrets with a key derived on the Trezor. Only ciphertext is stored on disk.
- [trezor-gpg-recovery](https://github.com/cyb3ralbert/trezor-gpg-recovery) — recover a Trezor-backed GPG identity from its seed phrase and verify that it produces the same fingerprint. See also [trezor-agent #335](https://github.com/romanz/trezor-agent/issues/335).
- [git-crypt + Trezor](https://kramgasse.com/git-crypt-trezor/) — unwrap a repository’s encryption key with the device on demand and keep the unwrapped key off disk.
- [hiddenjump](https://github.com/cyb3ralbert/hiddenjump) — reach a machine behind CGNAT through an SSH tunnel you run yourself.
- **MCP tool permissions** — grant individual write tools in [Telegram MCP](https://github.com/chigwell/telegram-mcp/pull/168), reject unknown tool names at startup in [Kubernetes MCP](https://github.com/Flux159/mcp-server-kubernetes/pull/356), and propose a tool allowlist for [Redis MCP](https://github.com/redis/mcp-redis/pull/161).

## Write-ups

- [Kubernetes The Hard Way starts at lab 01. This is chapter zero.](https://kramgasse.com/chapter-zero/)
- [What MCP servers actually expose](https://kramgasse.com/mcp-tool-exposure/)
- [Recovering a Trezor GPG identity from a seed phrase](https://kramgasse.com/trezor-gpg-recovery/)
- [Trezor as a TOTP vault](https://kramgasse.com/trezor-totp/)
- [git-crypt + Trezor](https://kramgasse.com/git-crypt-trezor/)

## Support

This work is freely available. Issues and corrections are welcome. If you’d like to support it, here’s my [Bitcoin donation page](https://kramgasse.com/donate/) and on-chain address.

```text
bc1qsjxlel37xp7yjmgwkhkk3k4kntmff6gyznwxhp
```

[Site](https://kramgasse.com) · [Telegram](https://t.me/cyb3ralbert) · [Email](mailto:cyberalbert@protonmail.ch)
