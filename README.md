# clone-lin-lfj-pricehelper

Experimental LIN clone of Trader Joe / LFJ Liquidity Book `PriceHelper`
(uint64-scale leftover of `convertDecimalPriceTo128x128` /
`convert128x128PriceToDecimal` with Q16 `SCALE=65536` `PRECISION=10000`,
and `getIdFromPrice` as the largest id with `getPrice(id) <= price`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/lfj_pricehelper/`, `make lfj-pricehelper-proof`).

## What this is

Original LIN (`src/lin_lfj_pricehelper.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Prices, ids and bin steps are function arguments.

## What this is not

- Not mainnet uint256 / uint24 / uint16 / int256 / unchecked / Q128.128 / `pow` / `log2` / `shiftDivRoundDown` / `mulShiftRoundDown` / `REAL_ID_SHIFT=2^23` parity
- Host 128.128 packing, Yul power and binary log are **not executed**
- BinHelper leftover (exact-match `get_id` plus constant-sum L), OracleHelper leftover, PairParameterHelper leftover, FeeHelper leftover, TreeMath leftover, Encoded leftover, SampleMath leftover and PackedUint128Math leftover are cloned separately
- uint24 ids, uint16 bin steps, WAD-scale decimals and negatives fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `dec_to_q16(10000) = 65536`; `dec_to_q16(20000) = 131072`; `dec_to_q16(5000) = 32768`
- dust `dec_to_q16(1) = 6` then `q16_to_dec(6) = 0`; `9999` rem `4464` round-trips to `9998`
- `get_base(10000) = 131072`; `get_exponent(7) = -1`
- `get_price(8, 10000) = 65536`; `(9, 10000) = 131072`; `(7, 10000) = 32768`
- floor `get_id(131071, 10000) = 8` rem `65535` (in-bin, not exact-match)
- `get_id(65698, 25) = 8`; reconstruction identity holds on exact bin prices
- below min / above max / uint24 / uint16 / WAD / negatives / `binStep=0` fail-close

## Upstream pin

- Repo: [lfj-gg/joe-v2](https://github.com/lfj-gg/joe-v2) `src/libraries/PriceHelper.sol`
- Commit: `067c6ccf5b8ff1526d03fa3e4c65ec45d01c1f73`
- Blob: `f587253059ed510d5eb3b334d6aaac5ef3cd9bcd` SHA-256 `15cd510359cf8d9a6db4ad6b9a3682a66d8b65a7d319c38734794cc073d00965`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
