### IPDA (Interbank Price Delivery Algorithm)
- Time then Price


IPDA Action Sequence
```mermaid
flowchart TD;
    id1((Consolidation))-->id2{Expansion}
    id2 --> id3((Retracement)) --> id5((Complete));
    id2 --> id4((Reversal)) --> id5
    id5 --> id1;
```