
Level 1 — Fundamentals
1. ⭐ What is Azure Service Bus?
2. Why do we need a message broker?
3. What problems does asynchronous communication solve?
4. ⭐ Synchronous vs asynchronous communication?
5. What is message-oriented middleware?
6. What is a Service Bus namespace?
7. What are producers and consumers?
8. ⭐ What is a Queue?
9. ⭐ What is a Topic?
10. ⭐ What is a Subscription?
11. ⭐ Queue vs Topic vs Subscription?
12. What is the publish-subscribe pattern?
13. What is the competing consumers pattern?
14. ⭐ Azure Service Bus vs Azure Storage Queue?
15. ⭐ Azure Service Bus vs Event Grid vs Event Hubs?
16. Azure Service Bus vs RabbitMQ vs Kafka?
17. What are Basic, Standard and Premium pricing tiers?
18. What is AMQP, and why does Service Bus use it?
Level 2 — Message Structure and Lifecycle
19. What is a Service Bus message?
20. What is the structure of a message?
21. What are system properties and application properties?
22. ⭐ What is MessageId?
23. ⭐ What is CorrelationId?
24. What is SequenceNumber?
25. What is DeliveryCount?
26. What is EnqueuedTime?
27. What is ContentType?
28. ⭐ What is Time to Live (TTL)?
29. What happens when a message expires?
30. What is scheduled message delivery?
31. How do you cancel a scheduled message?
32. What is message deferral?
33. How do you retrieve a deferred message?
34. ⭐ Explain the complete message lifecycle from producer to consumer.
Level 3 — Message Receiving and Settlement
35. ⭐ What are the different message receiving modes?
36. ⭐ What is PeekLock mode?
37. ⭐ What is ReceiveAndDelete mode?
38. ⭐ PeekLock vs ReceiveAndDelete?
39. What is message peeking?
40. ⭐ What is CompleteMessageAsync?
41. ⭐ What is AbandonMessageAsync?
42. ⭐ What is DeadLetterMessageAsync?
43. What is DeferMessageAsync?
44. ⭐ What is message lock duration?
45. What happens when a message lock expires?
46. What is automatic lock renewal?
47. What is MaxAutoLockRenewalDuration?
48. ⭐ What is AutoCompleteMessages?
49. What is MessageLockLostException?
50. 🔥 What happens if a consumer crashes after processing a message but before completing it?
Level 4 — Reliability, Retry and Dead-Letter Queue
51. ⭐ What is a Dead-Letter Queue (DLQ)?
52. Why do messages move to the DLQ?
53. ⭐ What is MaxDeliveryCount?
54. What is a poison message?
55. What is the difference between abandoning and dead-lettering a message?
56. How do you read messages from a DLQ?
57. How do you safely reprocess dead-lettered messages?
58. Do dead-lettered messages expire automatically?
59. ⭐ How does retry work in Azure Service Bus?
60. ⭐ What is the difference between SDK retry and business processing retry?
61. What is exponential backoff?
62. How do you implement delayed retries?
63. ⭐ What is duplicate detection?
64. How does duplicate detection use MessageId?
65. What is the duplicate detection history window?
66. ⭐ What is at-most-once, at-least-once and exactly-once delivery?
67. ⭐ Does Azure Service Bus guarantee exactly-once business processing?
68. 🔥 How do you implement an idempotent consumer?
Level 5 — Topics, Subscriptions and Message Routing
69. ⭐ How does a Topic distribute messages to multiple subscriptions?
70. Can multiple consumers listen to the same subscription?
71. What happens when multiple consumers listen to the same queue?
72. ⭐ What are subscription filters?
73. What is a SQL filter?
74. What is a correlation filter?
75. What is a Boolean filter?
76. SQL filter vs correlation filter?
77. What are subscription rules and actions?
78. What is the default subscription rule?
79. What is auto-forwarding?
80. 🔥 How do you route different message types to different microservices?
Level 6 — Ordering, Sessions and Transactions
81. ⭐ Does Azure Service Bus guarantee FIFO processing?
82. ⭐ What are Service Bus sessions?
83. What is SessionId?
84. How do sessions maintain ordered message processing?
85. What is a session lock?
86. What is session state?
87. Can multiple consumers process the same session simultaneously?
88. How do you process different sessions concurrently?
89. ⭐ What is partitioning?
90. What is PartitionKey?
91. What is the relationship between SessionId and PartitionKey?
92. ⭐ What are Service Bus transactions?
93. What are cross-entity transactions?
94. 🔥 Can Azure SQL and Service Bus participate in a single atomic transaction?
Level 7 — Performance and Scalability
95. ⭐ What is message prefetching?
96. How does PrefetchCount affect performance?
97. What happens when prefetched messages lose their locks?
98. ⭐ What is MaxConcurrentCalls?
99. What is MaxConcurrentSessions?
100. ⭐ How does message batching improve throughput?
101. How do you calculate the required number of consumers?
102. How do you handle Service Bus throttling?
103. What is backpressure?
104. What are Messaging Units in Premium Service Bus?
105. What are the message size, entity size and connection limits?
106. 🔥 How do you handle a message larger than the supported size limit?
Level 8 — .NET and Azure Functions Implementation
107. ⭐ How do you implement a Service Bus producer and consumer in C#?
108. What is ServiceBusClient?
109. What is ServiceBusSender?
110. What is ServiceBusReceiver?
111. ⭐ What is ServiceBusProcessor?
112. What is the difference between ServiceBusReceiver and ServiceBusProcessor?
113. ⭐ Why should Service Bus clients be reused through dependency injection?
114. How do you implement a Service Bus trigger in Azure Functions?
115. How do you configure concurrency and prefetching in host.json?
116. How does Azure Functions scale based on Service Bus workloads?
117. How do you implement manual message settlement in Azure Functions?
118. ⭐ How do you authenticate Service Bus using Managed Identity?
119. What is the difference between SAS and Entra ID authentication?
120. How do you implement graceful shutdown for a message consumer?
Level 9 — Production and System Design Scenarios
These are the questions I would focus on most for your experience level.
Scenario 1 — Duplicate payment
121. 🔥 A payment consumer deducts ₹10,000 successfully but crashes before completing the message. Service Bus delivers the message again. How do you prevent double deduction?
Scenario 2 — Database and messaging consistency
122. 🔥 An order is saved successfully in Azure SQL, but publishing the message to Service Bus fails. How do you guarantee eventual message publication?
123. What is the Transactional Outbox Pattern?
124. How do you implement the Inbox Pattern for duplicate processing prevention?
Scenario 3 — Long-running processing
125. 🔥 A message takes 15 minutes to process, but its lock duration is 60 seconds. How do you handle it?
126. What happens if automatic lock renewal fails during processing?
Scenario 4 — Message backlog
127. 🔥 Your queue receives 10,000 messages per second, but consumers process only 2,000 messages per second. How do you resolve the backlog?
128. How do you scale consumers without overwhelming Azure SQL?
Scenario 5 — Downstream service failure
129. 🔥 A third-party payment API is unavailable for two hours. How do you prevent repeated processing failures and DLQ flooding?
130. How do you combine retries, circuit breakers and scheduled messages?
Scenario 6 — Message ordering
131. 🔥 An order generates three events.
     - OrderCreated
     - PaymentCompleted
     - OrderShipped
How do you guarantee processing order for each order while processing thousands of different orders concurrently?
Scenario 7 — Distributed transactions
132. 🔥 Payment succeeds, but inventory reservation fails. How do you maintain consistency across microservices?
133. How do you implement Saga orchestration using Service Bus?
134. How do you implement Saga choreography using Topics?
Scenario 8 — Monitoring and observability
135. How do you monitor active messages and dead-lettered messages?
136. How do you configure alerts for increasing queue depth?
137. How do you identify messages waiting longer than five minutes?
138. How do you implement distributed tracing using Application Insights and OpenTelemetry?
139. How do you track a message across multiple microservices using CorrelationId?
Scenario 9 — Disaster recovery
140. What happens if the Azure region hosting Service Bus becomes unavailable?
141. What is Geo-Disaster Recovery?
142. What is Geo-Replication?
143. What is the difference between metadata replication and message data replication?
144. How do you design a highly available messaging architecture?
Scenario 10 — Architecture
145. Design an order processing system using Azure Service Bus.
146. Design a notification system supporting email, SMS and push notifications.
147. Design a payroll processing system for one million employees.
148. Design a retry mechanism with intervals of 1 minute, 5 minutes and 30 minutes.
149. Design a centralized DLQ monitoring and reprocessing system.
150. 🔥 Design a reliable event-driven microservices architecture with no lost business events and idempotent processing.
