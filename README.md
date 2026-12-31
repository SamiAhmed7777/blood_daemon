# blood_daemon

A profile-driven chain core: one set of code, one `Coin` profile per chain — the foundation for a
single daemon that runs for any coin it is given a profile for.

The idea is that the daemon is not forked per chain. A `Coin` profile carries the constants that
make a chain distinct (genesis hash, proof-of-work limit, address version bytes, ports, block
spacing, retarget interval), and the same code runs against any profile. Adding a coin means adding
a profile, a supported consensus-rule engine and its conformance tests, not a fork. A profile alone is not enough to implement a different proof or difficulty algorithm.

## Status: honest scope

This package is the **verifiable core**, not a full node yet.

Working and tested today:

- `Coin` profiles for Bitcoin and Litecoin mainnet, with constants checked against the chains' own
  genesis headers
- a Bitcoin mainnet header chain that enforces configured genesis identity, parent linkage,
  required difficulty bits, median time past and SHA256d proof-of-work

Since 0.2.0, `append` also enforces the difficulty retarget rule at every retarget boundary and
median time past from the first post-genesis header (via
[blood_chain](https://github.com/SamiAhmed7777/blood_chain)).

Not implemented yet (this is why it is not a full node):

- peer-to-peer networking (handshake, `version`/`verack`, `getheaders`/`headers`, `getdata`/`block`)
- block and transaction download and storage
- the UTXO set, mempool, and script validation
- chain reorganisation and chainwork comparison

## Install

```sh
blood pkg add github:SamiAhmed7777/blood_daemon@v0.2.0
```

## API

```blood
blood_daemon.bitcoin() -> Coin
blood_daemon.litecoin() -> Coin

blood_daemon.new_chain(move coin: Coin) -> Chain
blood_daemon.append(mut c: Chain, move h: blood_spv.Header) -> u64 fails { Error }
blood_daemon.height(c: Chain) -> u64
blood_daemon.tip(c: Chain) -> Option<blood_spv.Header>
blood_daemon.coin(c: Chain) -> Coin
blood_daemon.supports_header_validation(c: Coin) -> bool

pub struct Coin { name, ticker, p2p_port, p2pkh_version, p2sh_version, wif_version,
                  genesis_hash, pow_limit_bits, target_spacing, retarget_interval }
pub enum Error { BadGenesis { got: str }, NotLinked, BadPow, UnexpectedBits { bits: u32 },
                 BadTime { timestamp: u32 }, ChainRule, UnsupportedConsensus }
```

## Tests

```sh
blood test --engine vm    # 13 daemon tests; native requires Clang 16+
blood check   # ok
blood lint    # 0 findings
```

Real mainnet data:

- Bitcoin chain: genesis → block 1 → block 2 appended and linked, tip hashes to
  `000000006a625f06636b8bb6ac7b960a8d03705d1ace08b1a19da3fdcc99ddbd`.
- Litecoin genesis accepted by hash. **Its hash does not meet the target its own `bits` field
  encodes** — Litecoin's genesis is trusted, not mined — so the test asserts `check_pow` is false
  and that `append` still accepts it. Bitcoin's genesis does meet its target. That difference is
  why genesis is validated by hash and proof-of-work starts at height 1.
- Refusals: a genesis from the wrong chain (`.BadGenesis` with the offending hash), a header that
  skips its parent (`.NotLinked`), a repeated header (`.NotLinked`), a header with different
  `bits` (`.UnexpectedBits`), and a header whose nonce no longer meets the target (`.BadPow`).
  Each refusal leaves the chain height unchanged.

## Limits

- Pre-alpha and unaudited. It validates headers, not payments.
- Two coins are profiled. Neither Litecoin's legacy P2SH byte (5) nor any testnet/regtest profile
  is covered yet; `p2sh_version` is 50 for Litecoin, which is its modern P2SH byte.
- Only the exact built-in Bitcoin mainnet profile supports post-genesis validation. Modified or
  arbitrary profiles fail closed, including those with a copied BTC ticker or genesis.
- Bitcoin retargeting is implemented; full historical validation, future-time checks, chainwork
  comparison, and full block validation still need independent acceptance.
- MAZA requires its own consensus engine (including historical retarget/PoW/Hive behavior);
  do not substitute Bitcoin rules. TRI likewise requires its own reference-conformant engine.

## Related

- [blood_spv](https://github.com/SamiAhmed7777/blood_spv) — header, PoW target and merkle proof
  primitives this package builds on
- [blood_base58](https://github.com/SamiAhmed7777/blood_base58) — address encoding
- [blood_ripemd160](https://github.com/SamiAhmed7777/blood_ripemd160) — `hash160` for address payloads

MIT licensed.
