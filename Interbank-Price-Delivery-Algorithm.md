### IPDA (Interbank Price Delivery Algorithm)
- Time then Price are used to control price delivery
- IPDA seeks (attacks) liquidity, buy side or sell side, typically once liquidity is taken from one level the algorithm will seek the opposite level of liquidity.
- The algorithm uses liquidity to pair orders for directional price swings.
- Smart Money takes advantage of this and profits from order pairing and price swings. 
- IPDA is executes the Market Maker Buy/Sell Model to the benefit of Smart Money.

- IPDA Action Sequence
```mermaid
flowchart TD;
    
    id1((Consolidation)) --> id2{{Expansion}} -- spool --> id2;
    id2 --> id3((Retracement)) --> id2;
    id2 --> id4((Reversal));
    id3 --> id5((Price<br/>Delivery<br/>Complete));
    id4 --> id5;
    id2 --> id5;
    id5 -- loop --> id1;
```
