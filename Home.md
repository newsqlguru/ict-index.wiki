Welcome to the ict-index wiki, a resource for learning ICT concepts.

- Interbank Price Delivery Algorithm 
  - Action Sequence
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
- Recommended Video Series
![image](https://user-images.githubusercontent.com/13722748/212550095-24cd186d-b17b-4195-8a99-9258720f4bef.png)

