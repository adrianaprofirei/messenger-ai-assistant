# Architecture

Structure-only export of two n8n workflows. Node parameters — queries, prompts,
endpoints, credentials — are removed; only the graph remains.

Shapes follow node role: rounded = trigger, diamond = branch, slanted = wait,
cylinder = database, rectangle = external call or code. Dotted edges are model
and memory attachments to the agent rather than flow.

## Conversation flow

One webhook serves every connected Page and splits three ways: the verification
handshake, a real inbound message, and everything else. Inbound messages are
batched per sender before a reply is generated, so several messages sent in
quick succession produce one answer instead of several.

```mermaid
flowchart TD
  Webhook(["Webhook"])
  If{"If"}
  RespondtoWebhook["Respond to Webhook"]
  AIAgent["AI Agent"]
  OpenAIChatModel["OpenAI Chat Model"]
  HTTPRequest["HTTP Request"]
  HasMessageText{"Has Message Text"}
  GetPageToken[("Get Page Token")]
  Ack200["Ack 200"]
  PostgresChatMemory[("Postgres Chat Memory")]
  IsNewComment{"Is New Comment"}
  AckComment200["Ack Comment 200"]
  GetPageComment[("Get Page (Comment)")]
  BuildGreeting["Build Greeting"]
  SendCommentDM["Send Comment DM"]
  BufferMessage[("Buffer Message")]
  ClaimBatch[("Claim Batch")]
  IsLeader{"Is Leader"}
  BuildMessage["Build Message"]
  subgraph GW["25-second grouping window — leader only"]
    direction TB
    WaitSeen[/"Wait Seen"/]
    MarkSeen["Mark Seen"]
    WaitTyping[/"Wait Typing"/]
    TypingOn["Typing On"]
    WaitBatch[/"Wait Batch"/]
    CollectBatch[("Collect Batch")]
  end
  Webhook --> |GET verify| If
  Webhook --> |POST events| HasMessageText
  If --> |yes| RespondtoWebhook
  OpenAIChatModel -.-> AIAgent
  AIAgent --> BuildMessage
  HasMessageText --> |yes| Ack200
  HasMessageText --> |no| IsNewComment
  GetPageToken --> BufferMessage
  Ack200 --> GetPageToken
  IsNewComment --> |yes| AckComment200
  IsNewComment --> |no| RespondtoWebhook
  AckComment200 --> GetPageComment
  GetPageComment --> BuildGreeting
  BuildGreeting --> SendCommentDM
  PostgresChatMemory -.-> AIAgent
  BufferMessage --> ClaimBatch
  ClaimBatch --> IsLeader
  WaitSeen --> MarkSeen
  MarkSeen --> WaitTyping
  WaitTyping --> TypingOn
  TypingOn --> WaitBatch
  WaitBatch --> CollectBatch
  CollectBatch --> AIAgent
  IsLeader --> |yes| WaitSeen
  BuildMessage --> HTTPRequest
  classDef trigger  stroke:#2563eb,stroke-width:2px
  classDef decision stroke:#d97706,stroke-width:2px
  classDef wait     stroke:#7c3aed,stroke-width:2px
  classDef store    stroke:#0891b2,stroke-width:2px
  classDef ext      stroke:#059669,stroke-width:2px
  classDef ai       stroke:#dc2626,stroke-width:2px
  class Webhook trigger
  class If,HasMessageText,IsNewComment,IsLeader decision
  class WaitSeen,WaitTyping,WaitBatch wait
  class GetPageToken,PostgresChatMemory,GetPageComment,BufferMessage,ClaimBatch,CollectBatch store
  class RespondtoWebhook,HTTPRequest,Ack200,AckComment200,SendCommentDM,MarkSeen,TypingOn ext
  class AIAgent,OpenAIChatModel ai
```

**Message grouping.** `Claim Batch` elects one leader per sender via an
`INSERT … ON CONFLICT DO NOTHING`; non-leaders exit at `Is Leader`. The leader
holds the conversation open across the 12s + 5s + 8s = **25 second** window
above, marking the thread seen and showing a typing indicator while later
messages accumulate, then drains them in order.

That 25s figure is load-bearing outside the workflow. The container stop grace
period must exceed it or a deploy kills conversations mid-window, and worker
concurrency has to assume each conversation holds a slot for the full 25s rather
than the ~2s of actual work.

Note that `Respond to Webhook` is reached from two directions — it echoes the
challenge during verification, and it is also where non-message events are
discarded.

## Scheduled follow-up

```mermaid
flowchart LR
  Every10Minutes(["Every 10 Minutes"])
  ClaimDue[("Claim Due")]
  BuildFollowup["Build Followup"]
  SendFollowup["Send Followup"]
  MarkSent[("Mark Sent")]
  SendConfirmed{"Send Confirmed?"}
  LogSendError[("Log Send Error")]
  Every10Minutes --> ClaimDue
  ClaimDue --> BuildFollowup
  BuildFollowup --> SendFollowup
  SendFollowup --> SendConfirmed
  SendConfirmed --> |yes| MarkSent
  SendConfirmed --> |no| LogSendError
  classDef trigger  stroke:#2563eb,stroke-width:2px
  classDef decision stroke:#d97706,stroke-width:2px
  classDef wait     stroke:#7c3aed,stroke-width:2px
  classDef store    stroke:#0891b2,stroke-width:2px
  classDef ext      stroke:#059669,stroke-width:2px
  classDef ai       stroke:#dc2626,stroke-width:2px
  class Every10Minutes trigger
  class SendConfirmed decision
  class ClaimDue,MarkSent,LogSendError store
  class SendFollowup ext
```

Polls for due rows, sends, and records the outcome. The false branch of
`Send Confirmed?` writes the provider's rejection reason to the row, so failures
are diagnosable after the fact rather than disappearing into an execution that
reports success.
