# Uniswap V2 flash swap arbitrage

A contract that borrows tokens from one Uniswap V2 style pair, swaps them on a second router,
and repays the first pair inside the same transaction, keeping the difference if there is one.

This is a derivative of Daniel Espendiller's
[uniswap-arbitrage-flash-swap](https://github.com/Haehnchen/uniswap-arbitrage-flash-swap). The
structured error codes (`e00` to `e16`) in `Flashswap.sol` come from that project, and so does
the flow: check profitability off chain, then start and repay in one call.

## How the swap works

```
startArbitrage(maxBlock, tokenPay, tokenSwap, amount, sourceRouter, targetRouter, sourceFactory)
  |
  +- require block.number <= maxBlock, otherwise revert with e00
  +- check(): price the round trip, revert with e01 when there is no profit
  +- call pair.swap() on the source pair, asking to borrow amount
        |
        +- uniswapV2Call() fires inside the same transaction
              +- swap the borrowed tokens on the target router
              +- repay the source pair with the fee
              +- keep the remainder
```

The loan has no collateral because the whole sequence is atomic: if the repayment does not
happen in the same call, the pair reverts and the borrow never existed.

## Files

```
Flashswap.sol              the arbitrage contract
Flashswaptest.sol          variant kept while experimenting
UniswapV2Library.sol       pair address and amount maths copied from the pair contract
interfaces/                the subset of the Uniswap V2 and ERC20 interfaces the contract uses
utils/                     SafeMath, Ownable, Context
Migrations.sol             truffle migration stub
```

## Building

The pragma is `>=0.6.6 <0.8.0`, so a 0.6 or 0.7 compiler. With truffle or hardhat:

```bash
npx hardhat compile
```

`UniswapV2Library.sol` uses `SafeMath`, so the 0.8 line is out unless it is removed.

## Before you deploy this

- The contract calls `router.swapExactTokensForTokens` on a target router that must be funded
  or reachable; a profitable path found off chain is usually gone by the time the transaction
  lands.
- `owner` is set in the constructor and there is no withdrawal function in this version, so
  any profit stays in the contract address. Add one that only the owner can call before
  putting real funds anywhere near it.
- There are no tests. The parts worth covering are the profit calculation and the repayment
  maths, both of which are arithmetic and can be tested without forking a chain.
- Arbitrage on public chains is a competitive, latency-bound activity. Treat this repository
  as a study of the flash swap mechanism rather than a bot.
