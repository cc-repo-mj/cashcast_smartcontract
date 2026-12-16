# CashCast vault v2 contracts

Two [CashScript](https://cashscript.org) contracts for Bitcoin Cash with
CashTokens. They hold the coins of trading accounts on
[CashCast](https://cashcast.bet), a prediction market paid in BCH.

> **Not audited. Use at your own risk.** These contracts are published as is,
> with no warranty and no promise of review, fixes or support. Anyone who
> deposits into them, or trades through an account they hold, does so at
> their own risk.

| File | Contract |
|---|---|
| `contracts/account_vault_v2.cash` | `AccountVaultV2(operatorPk, tokenCategory, claimWindow, rebutWindow)`: one coin per account. |
| `contracts/treasury_mint_v2.cash` | `TreasuryMintV2(operatorPk, tokenCategory, vaultLock)`: the fungible reserve and the minting baton. Mints new accounts and tops up existing ones. |

Each `.json` beside a contract is its compiled artifact (cashc 0.13.2).

## How it works

A user who trades from a vault keeps their money in one coin under a shared
covenant, co-signed by the site's operator key. Bets change only the site's
ledger; realized profit and loss moves between coins in settlement
transactions that both sides sign.

**The problem with a plain exit.** If an owner can leave alone with the whole
coin after a wait, an owner who loses a bet can refuse to sign the
settlement, wait, and leave with the stake owed to the other side.

**What version 2 does.** Each account names a second key, the trading key.
Whenever the account commits coins to trading, that key signs a note: "L
satoshis of this account are committed". Leaving alone becomes announce, then
wait. During the wait the operator can show the latest note; the contract
holds L back and pays the rest to the owner at once. The owner can overturn an
out-of-date note with a later one the operator signed. If the operator never
answers, the owner takes everything when the window ends.

### Account commitment and note

The account NFT is mutable and held only by the vault covenant.

```
commitment = ownerPkh(20) | tradingPkh(20) | epoch(4) | state(1) | seq(4) | cap(8)
             state: 0 active, 1 exiting, 2 claimed; seq is set only while claimed
note       = "CCV2" | tokenCategory(32) | ownerPkh(20) | epoch(4) | seq(4) | L(8)
             signed over sha256(note), checked with OP_CHECKDATASIG
```

Integers are little-endian script numbers. Every account coin's fungible
token amount equals its satoshis (the peg). Amounts under 1,000 satoshis are
ignored in both directions, so neither side can block a spend with an output
too small to relay.

### Functions

| Contract | Function | Signed by | Allowed when | Effect |
|---|---|---|---|---|
| TreasuryMintV2 | `deposit` | operator + owner | always | Mints a new account: active, epoch 0, the owner's trading key and cap. The reserve drops by the deposit. |
| TreasuryMintV2 | `topUp` | operator (with the account's `cooperativeMove`) | account at input 0 | Grows an existing account by what the reserve gives up. |
| AccountVaultV2 | `cooperativeMove` | operator + owner | any state | Withdraw, settle, change key or cap, call off an exit. Output i is either the owner's address or the account again: active, epoch + 1. |
| AccountVaultV2 | `startExit` | owner | active | Same coin, marked exiting. The claim window starts. |
| AccountVaultV2 | `claim` | operator + a trading-key note | exiting | Holds back min(L, cap, value); pays the rest to the owner. |
| AccountVaultV2 | `rebut` | owner + a later operator-signed note | claimed | Operator keeps the later amount; the difference goes to the owner. |
| AccountVaultV2 | `finishExit` | owner | exiting, after `claimWindow` | Owner takes the whole coin. |
| AccountVaultV2 | `finishClaim` | operator | claimed, after `rebutWindow` | Operator takes the hold. |

### Intended properties

These describe the design, not a warranty.

1. The operator alone cannot move an active or exiting coin. On its own it can
   only take a claimed hold, and only after the rebut window.
2. A claim needs a note from the owner's trading key, naming this deployment's
   token category, this owner and the coin's current epoch. The hold is at
   most min(L, cap, value).
3. The owner can always leave alone: after `startExit`, either nobody claims
   and the owner takes the whole coin after `claimWindow`, or the operator
   claims and the owner receives value minus the hold in that same
   transaction.
4. The owner alone cannot take a committed amount. After a valid claim, the
   owner gets the hold back only with a later note the operator signed.
5. Old notes die with their epoch: every `cooperativeMove` raises it by one.
6. The fungible supply is fixed at genesis and can only shrink. Tokens of the
   category exist only in account coins and the treasury.
7. A note names the owner and the epoch, not the coin, so an owner must hold
   only one coin. Top-ups grow the existing coin; the contracts cannot stop
   two separate deposits for one owner, so the operator must refuse the
   second.
8. No function succeeds without the operator's signature, the owner's, or
   both.

Deliberate trade-offs: the operator must stay online to answer an exit within
`claimWindow`; the owner must keep the notes the operator co-signs, to rebut a
stale claim; a stolen trading key together with the operator can take up to
the cap the owner set.

## Compiling and checking the artifacts

With Node.js installed:

```
npx cashc@0.13.2 -A contracts/account_vault_v2.cash
npx cashc@0.13.2 -A contracts/treasury_mint_v2.cash
```

Each prints the contract's bytecode as ASM; it should equal the `bytecode`
field of the `.json` beside it. To rebuild an artifact:

```
npx cashc@0.13.2 contracts/account_vault_v2.cash -o contracts/account_vault_v2.json
```

Comments in the contracts mention test files, the transaction builder and a
design document from the site's own repository. Those are not part of this
publication.

## Reporting a problem

Please report anything that breaks the properties above by opening an issue on
this repository, or by email to
[cashcast.bet@mailfence.com](mailto:cashcast.bet@mailfence.com). Issues are
public; use email for anything that should not be public yet.

Nothing is promised in return: no payment, and no fix or answer by a set date.

## Links

- Site: <https://cashcast.bet>
- Social media: <https://topics.cash/t/cashcast-bet>

## Licence

MIT. See [LICENSE](LICENSE). The software is provided "as is", without
warranty of any kind.
