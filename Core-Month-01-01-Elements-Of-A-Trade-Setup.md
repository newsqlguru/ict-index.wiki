## ICT Mentorship Core Content - Month 1 - Elements Of A Trade Setup

- https://youtu.be/0LhteuLVuDU?list=PLVgHx4Z63paYzh3KwUFX0UHQUf31CAEXk

- 1

### Key Terms

### Content

- Deep Dive Series

  - Market Maker
  - Precision Trading
  - Sniper

- Context or Framework Frame the Trade Idea

  - Consolidation, a small range of price action allowing Market Makers to accumulate orders above and below the range.
  - Expansion, a dynamic price move away from consolidation, larger and more energetic price moves.
  - Retracement, a small price move in the opposite direction of larger price swing.
  - Reversal, a Market Structure Shift that changes the larger price swing to the opposite direction.

- The market will only be in one of these conditions at a time.

- Reference Points in Institutional Order Flow

  - Orderblocks
  - Fair Value Gap & Liquidity Voids
  - Liquidity Pools
  - Equilibrium

- IPDA

  - IPDA Market Condition Flow

  - Video Reference
    - https://youtu.be/XwYYWBttWro?list=PLVgHx4Z63paYzh3KwUFX0UHQUf31CAEXk&t=1032

- Always starts with Consolidation to -> Expansion

```mermaid
flowchart LR;

    id1(Consolidation) -- Always --> id2(Expansion);
```

- Expansion to -> Retracement or Reversal

```mermaid
flowchart LR;

    id1(Expansion) --> id2{Retracement <br/> or <br/> Reversal?};
    id2 --> id3(Retracement);
    id2 --> id4(Reversal);
```

- Retracement to prior Orderblock left during initial Expansion to another -> Expansion in the same direction.

```mermaid
flowchart LR;

    id1(Retracement) --> id2[Supportive <br/> Orderblock];
    id2 --> id3(Expansion);
```

- Reversal to -> Expansion in Reversal direction to -> Consolidation

```mermaid
flowchart LR;

    id1(Reversal) --> id2(Expansion towards <br/> Reversal Target);
    id2 --> id3(Consolidation);
```

- Never Consolidation -> Retracement

```mermaid
flowchart LR;

    id1(Consolidation) --X NEVER X--> id2(Retracement);
```

- Never Consolidation -> Reversal

```mermaid
flowchart LR;

    id1(Consolidation) --X NEVER X--> id2(Reversal);
```

- We need to know where the market is now, what phase is it in?

  - What is the next likely to condition?
  - What is the prior condition?

- Everything starts with consolidation, Market Makers are keeping price in a tight range to build orders on both sides of the consolidation range. Until there is enough money on the high/low of range defined by consolidation.

  - Which ever side of the range has the most amount of money to be absorbed is the direction the market is going to move towards.

  - We don't always know which direction

  - We wait for expansion

    - It is the clue of the market direction

  - Then we wait for retracement or a consolidation or a reversal

  - Always wait for first expansion.

    - May have to wait for retracement of consolidation

- Expansion

  - When price moves quickly from equilibrium.
  - Expansion shows Market Maker Pricing Model.

  - Moves to Orderblock

    - Wait for price expand then retrace to Orderblock.

    - Orderblocks are left near or at equilibrium

  - Use fib tool on consolidation high/low, find 0.5% for equilibrium.

    - Check how many times price touches equilibrium level, from above and below, in the consolidation box.

      - Is price hanging around the level?

    - Eventually the market will move away from equilibrium, and leave an Orderblock at equilibrium. This is teh origin of the move.

    - Price will move away expanding.

    - Price will retrace to the Orderblock.

      - This is the trade entry.

    - Last Down candle at equilibrium, before move is Bullish Orderblock.

    - Last Up candle at equilibrium, before move is Bearish Orderblock.

- Retracement

  - Price moves back inside the recently traded price range.

  - Trading inside of range. High/Low trade in range.

    - Indicates Market Makers willingness to reprice to levels not efficiently traded, for Fair Value.

    - We look for Fair Value Gaps and Liquidity Voids in Retracement Conditions.

    - Retracement will draw price to voids and gaps.

  - Very fast runs/drops will want to be closed in as they created gaps and voids, inefficiencies in price delivery

- Reversal

  - Look for liquidity pools.

    - Indicates Market Makers have run a level of stops (old high/low) and a significant move in the opposite direction should unfold.

  - Look for price to move to old high/low as the target of the reversal.

- Consolidation

  - Price moves in a range.
  
  - Equilibrium, 50% of the consolidation range
  
  - Market Makers are allowing orders to build on both sides of the market.
  
  - Expect a new expansion near term.
  
  - Look for the expansion (Impulse Swing in Price) away from equilibrium of consolidation range.
  
  - Consolidation range is defined by Bodies of candles not Wicks.
  
  - Price will expand away then return to equilibrium, then expand for the bigger move.

- Find one setup out of three or find all three setups.

- Within Daily Time Frame

  - Equilibrium

  - Orderblock

  - Void Gaps

### Notes

- Find 10 occurrences in past price action and log them in your trade journal.

- Extra credit if found on multiple time frames.

---
