

```mermaid
sequenceDiagram
  participant U as User
  participant loadFeed
  participant openNewsModal
  participant triggerAnalysis
  participant openDigestModal
  participant addToQueue
  participant confirmDispatch

  U->>loadFeed: page load / 30s interval
  loadFeed-->>U: render cards

  U->>openNewsModal: click card
  U->>triggerAnalysis: click "Analyze"
  triggerAnalysis-->>openDigestModal: json { data, similarity }

  U->>addToQueue: click "加入週報"
  alt queue < 3
    addToQueue->>loadFeed: saveQueue → reload
  else queue === 3
    addToQueue->>addToQueue: POST /render → pendingHtml
    addToQueue-->>U: openPreviewModal(html)
    U->>confirmDispatch: click "Dispatch"
    confirmDispatch->>loadFeed: clearQueue → reload
  end
```