# clone-lin-uniswap-v4-swapmath

Experimental LIN clone of Uniswap v4 `SwapMath.getSqrtPriceTarget` plus the `computeSwapStep` exact-in/out fee split (`MAX_SWAP_FEE = 1e6`, uint64-scale).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_swapmath/`, `make uniswap-v4-swapmath-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_swapmath.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Prices, remaining amounts and fee pips are function arguments.

## What this is not

- Not mainnet uint256 / Uniswap v4 pool parity
- Yul assembly, FullMath 512-bit product, SqrtPriceMath getAmount0Delta / getNextSqrtPriceFromInput, uint160 Q64.96 and uint128 liquidity are **not executed**
- LPFeeLibrary, ProtocolFeeLibrary and ParseBytes/BeforeSwapDelta leftover are cloned separately
- Exact-out with `feePips == 1e6` fail-closes
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/SwapMath.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- Blob: `92599e5d328df9ebdcc576afb355bddbf982c710` SHA-256 `eb3971ea0ba84ff0a01f2fbe43f62f9c393121ef1724774ed3f3ab7760780e4a`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
