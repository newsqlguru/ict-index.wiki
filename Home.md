Welcome to the ict-index wiki!

IPDA Action Sequence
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