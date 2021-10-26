Github kind of sucks, so support for this is not native on github. To see these state diagrams, make sure to have [the following chrome extension enabled](https://chrome.google.com/webstore/detail/mermaid-diagrams/phfcghedmopjadpojhmmaffjmfiakfil?hl=en-US) (and view this page in chrome).

```mermaid
sequenceDiagram
  A->> B: Query
  B->> C: Forward query
  Note right of C: Thinking...
  C->> B: Response
  B->> A: Forward response
```
