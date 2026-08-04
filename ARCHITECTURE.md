# Architecture

Structure-only export of two n8n workflows. Node parameters — queries, prompts,
endpoints, credentials — are removed; only the graph remains.

## Conversation flow

Single webhook, three branches. Inbound messages are batched per user before a
reply is generated, so several messages sent in quick succession produce one
answer instead of several.

```mermaid
flowchart TD
  Webhook([Webhook])
  If{"If"}
  RespondtoWebhook["Respond to Webhook"]
  AIAgent[["AI Agent"]]
  OpenAIChatModel["OpenAI Chat Model"]
  HTTPRequest["HTTP Request"]
  HasMessageText{"Has Message Text"}
  GetPageToken[("Get Page Token")]
  Ack200["Ack 200"]
  PostgresChatMemory["Postgres Chat Memory"]
  IsNewComment{"Is New Comment"}
  AckComment200["Ack Comment 200"]
  GetPageComment[("Get Page (Comment)")]
  BuildGreeting["Build Greeting"]
  SendCommentDM["Send Comment DM"]
  BufferMessage[("Buffer Message")]
  ClaimBatch[("Claim Batch")]
  WaitSeen[/"Wait Seen"/]
  MarkSeen["Mark Seen"]
  WaitTyping[/"Wait Typing"/]
  TypingOn["Typing On"]
  WaitBatch[/"Wait Batch"/]
  CollectBatch[("Collect Batch")]
  IsLeader{"Is Leader"}
  BuildMessage["Build Message"]
  Webhook --> |GET| If
  Webhook --> |POST| HasMessageText
  If --> |true| RespondtoWebhook
  OpenAIChatModel -.-> AIAgent
  AIAgent --> BuildMessage
  HasMessageText --> |true| Ack200
  HasMessageText --> |false| IsNewComment
  GetPageToken --> BufferMessage
  Ack200 --> GetPageToken
  IsNewComment --> |true| AckComment200
  IsNewComment --> |false| RespondtoWebhook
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
  IsLeader --> |true| WaitSeen
  BuildMessage --> HTTPRequest
```

**Message grouping.** `Claim Batch` elects one leader per user via an
`INSERT … ON CONFLICT DO NOTHING`; non-leaders exit at `Is Leader`. The leader
holds the conversation open across a 12s + 5s + 8s = **25 second** window,
marking the thread seen and showing a typing indicator while later messages
accumulate, then drains them in order.

That 25s figure is load-bearing elsewhere: container `stop_grace_period` must
exceed it or a deploy kills conversations mid-window, and worker concurrency has
to account for each conversation holding its slot for the full 25s rather than
the ~2s of actual work.

## Scheduled follow-up

```mermaid
flowchart LR
  Lafiecare10min([La fiecare 10 min])
  ClaimDue[("Claim Due")]
  BuildFollowup["Build Followup"]
  SendFollowup["Send Followup"]
  MarkSent[("Mark Sent")]
  Chiarsatrimis{"Chiar s-a trimis?"}
  LogSendError[("Log Send Error")]
  Lafiecare10min --> ClaimDue
  ClaimDue --> BuildFollowup
  BuildFollowup --> SendFollowup
  SendFollowup --> Chiarsatrimis
  Chiarsatrimis --> |true| MarkSent
  Chiarsatrimis --> |false| LogSendError
```

Polls for due rows, sends, and records the outcome. The false branch of the
send-check writes the provider's rejection reason to the row, so failures are
diagnosable after the fact rather than disappearing into a successful execution.
