
1. Azure Functions Fundamentals
1. ⭐ What is Azure Functions?
2. What is serverless computing?
3. What is Function as a Service (FaaS)?
4. ⭐ How does Azure Functions work internally?
5. What is an Azure Function App?
6. What is the difference between a Function and a Function App?
7. Can a Function App contain multiple functions?
8. Can multiple functions share the same resources?
9. ⭐ What is the difference between Azure Functions and Azure App Service?
10. What is the difference between Azure Functions and Azure WebJobs?
11. What is the difference between Azure Functions and Logic Apps?
12. Azure Functions vs Azure Container Apps?
13. Azure Functions vs Kubernetes background workers?
14. When should you use Azure Functions?
15. When should you avoid Azure Functions?
16. What are the advantages and disadvantages of serverless architecture?
17. Are Azure Functions stateless or stateful?
18. What programming languages are supported?
19. What is event-driven architecture?
20. What are the common use cases of Azure Functions in microservices?
2. Internal Architecture and Runtime
21. ⭐ Explain the internal architecture of Azure Functions.
22. What is Azure Functions Runtime?
23. What is the Azure Functions host?
24. What is a language worker process?
25. ⭐ What is the difference between in-process and isolated worker models?
26. Why was the isolated worker model introduced?
27. How does the isolated worker communicate with the Functions host?
28. What is the role of gRPC in the isolated worker model?
29. What happens internally when a function is triggered?
30. ⭐ What is the Azure Functions scale controller?
31. How does the runtime discover functions?
32. What is a function listener?
33. What is the difference between a host instance and a worker process?
34. Can a single host run multiple worker processes?
35. What is FUNCTIONS_WORKER_RUNTIME?
36. What is FUNCTIONS_EXTENSION_VERSION?
37. What is FUNCTIONS_WORKER_PROCESS_COUNT?
38. What is the purpose of host.json?
39. What is the purpose of local.settings.json?
40. What is the purpose of function.json?
41. Why does Azure Functions require a storage account in common configurations?
42. ⭐ What is AzureWebJobsStorage?
43. What happens if the host storage account becomes unavailable?
44. What are extension bundles?
45. How do you migrate from the in-process model to the isolated worker model?
3. Hosting Plans
46. ⭐ What are the different hosting options for Azure Functions?
47. What is the Consumption plan?
48. What is the Flex Consumption plan?
49. What is the Premium plan?
50. What is the Dedicated App Service plan?
51. How do you host Azure Functions on Azure Container Apps?
52. ⭐ Consumption vs Flex Consumption vs Premium vs Dedicated?
53. How does billing work across hosting plans?
54. What is the execution timeout for each hosting plan?
55. Can an Azure Function run indefinitely?
56. What is Always On?
57. What are always-ready instances?
58. What are prewarmed instances?
59. ⭐ Which hosting plan should you choose for a latency-sensitive API?
60. Which hosting plan is suitable for unpredictable workloads?
61. Which hosting plan is suitable for long-running background processing?
62. Which hosting options support VNet integration?
63. Can multiple Function Apps share a hosting plan?
64. Can we change the hosting plan after deployment?
65. How does memory allocation work across hosting plans?
66. How do you calculate the cost of executing a function?
67. What is GB-second billing?
68. How do you reduce Azure Functions hosting costs?
69. How do you configure maximum scale-out limits?
70. 🔥 How would you select a hosting plan for processing 100 million events per day?
4. Triggers and Bindings
71. ⭐ What is a trigger?
72. What is a binding?
73. ⭐ What is the difference between triggers and bindings?
74. What are input bindings?
75. What are output bindings?
76. Can a function have multiple triggers?
77. Can a function have multiple input bindings?
78. Can a function have multiple output bindings?
79. Can a function execute without a trigger?
80. What are the different types of triggers?
81. What is binding expression syntax?
82. What is binding metadata?
83. How do you dynamically resolve binding parameters?
84. What is the difference between bindings and Azure SDK clients?
85. ⭐ When should you use SDK clients instead of output bindings?
86. How do you handle output binding failures?
87. Can output bindings participate in database transactions?
88. How do you configure binding connection settings?
89. How do identity-based binding connections work?
90. How do you implement custom bindings?
5. HTTP Trigger
91. ⭐ How does an HTTP-triggered Azure Function work?
92. What HTTP methods are supported?
93. How do you define custom routes?
94. How do you remove the default /api route prefix?
95. What are the different authorization levels?
96. ⭐ What is the difference between Anonymous, Function and Admin authorization?
97. What is a function key?
98. What is a host key?
99. What is a master key?
100. What is the difference between function keys and JWT authentication?
101. How do you read query parameters?
102. How do you read request headers?
103. How do you deserialize the request body?
104. How do you implement request validation?
105. ⭐ How do you secure HTTP-triggered functions using Entra ID?
106. How do you configure CORS?
107. How do you integrate Azure API Management?
108. How do you implement rate limiting?
109. ⭐ What is the difference between HTTP response timeout and function execution timeout?
110. 🔥 How do you design an HTTP function that initiates a 30-minute operation?
6. Timer Trigger
111. ⭐ What is a Timer Trigger?
112. How does a Timer Trigger work internally?
113. What is an NCRONTAB expression?
114. How do you schedule a function every five minutes?
115. How do you schedule a function every day at midnight IST?
116. How do you configure the time zone?
117. What is RunOnStartup?
118. What is UseMonitor?
119. What is IsPastDue?
120. ⭐ What happens if a Timer Trigger execution takes longer than its schedule interval?
121. 🔥 If a Function App scales to 10 instances, will a Timer Trigger execute 10 times?
122. How does Azure prevent duplicate timer executions across scaled-out instances?
123. What is the role of storage leases in Timer Triggers?
124. What happens when a scheduled execution is missed?
125. How do you implement retries for failed Timer Triggers?
126. Can you change the schedule dynamically using application settings?
127. How do you manually invoke a Timer Trigger?
128. How do you disable a Timer Trigger temporarily?
129. How do you prevent scheduled jobs from running in staging slots?
130. How do you implement distributed scheduled processing?
7. Azure Service Bus Trigger
131. ⭐ How does a Service Bus Trigger work internally?
132. What is the difference between Queue and Topic triggers?
133. What is a subscription?
134. What is Peek-Lock mode?
135. What is Receive-and-Delete mode?
136. ⭐ When is a Service Bus message marked as completed?
137. What happens if a function throws an exception?
138. What happens if a function crashes after processing a message?
139. What is automatic message completion?
140. How do you manually complete a message?
141. What is the difference between Complete, Abandon, Defer and Dead-letter?
142. ⭐ What is a message lock?
143. What is lock duration?
144. What is automatic lock renewal?
145. What is maxAutoLockRenewalDuration?
146. ⭐ What happens when a message lock expires during processing?
147. What is MessageLockLostException?
148. What is maxConcurrentCalls?
149. What is prefetchCount?
150. What is the relationship between prefetching and lock expiration?
151. How do you implement batch message processing?
152. What is maxMessageBatchSize?
153. ⭐ What is a Dead-Letter Queue (DLQ)?
154. When is a message moved to the DLQ?
155. What is MaxDeliveryCount?
156. How do you reprocess dead-letter messages?
157. What is a poison message?
158. ⭐ How do you prevent duplicate message processing?
159. How do you implement idempotency?
160. What is Service Bus duplicate detection?
161. What are Service Bus sessions?
162. ⭐ How do you maintain message ordering?
163. How do you process messages sequentially for a particular customer?
164. How do you process multiple sessions concurrently?
165. How do you authenticate Service Bus using Managed Identity?
166. How does Service Bus Trigger scale automatically?
167. How do you limit message processing concurrency?
168. How do you implement delayed retries?
169. What is the difference between SDK retries and message redelivery?
170. 🔥 What happens if a database transaction succeeds but message completion fails?
8. Azure Storage Queue Trigger
171. What is a Storage Queue Trigger?
172. ⭐ Storage Queue vs Service Bus Queue?
173. How does queue polling work?
174. What is visibility timeout?
175. What is dequeueCount?
176. What is maxDequeueCount?
177. What is a poison queue?
178. How do you configure batchSize?
179. What is newBatchThreshold?
180. How do you process queue messages sequentially?
181. What happens when a function crashes during processing?
182. How do you prevent duplicate message processing?
183. How do you configure polling intervals?
184. How does Storage Queue Trigger scale?
185. How do you reprocess poison queue messages?
9. Blob Trigger
186. ⭐ How does a Blob Trigger work?
187. What is the difference between polling-based and event-based Blob Triggers?
188. How does Azure Functions track processed blobs?
189. What are blob receipts?
190. What happens when an existing blob is updated?
191. How do you filter blobs based on file extensions?
192. How do you retrieve blob metadata?
193. How do you trigger a function when a blob is deleted?
194. How do you process large files without loading them into memory?
195. ⭐ How do you process a 10 GB CSV file using Azure Functions?
196. What happens if blob processing fails?
197. How do you handle duplicate blob events?
198. How do you prevent recursive Blob Trigger execution?
199. Blob Trigger vs Event Grid Trigger?
200. How do you process thousands of uploaded files concurrently?
10. Event Hub and Event Grid Triggers
201. ⭐ What is Event Hub Trigger?
202. How does Event Hub partitioning work?
203. What is a consumer group?
204. What is checkpointing?
205. What is an offset?
206. What is a partition ownership lease?
207. How does an Event Hub Trigger distribute partitions across instances?
208. ⭐ How many instances can actively consume 10 partitions within one consumer group?
209. How do you process events in batches?
210. What happens when one event in a batch fails?
211. How do you replay Event Hub events?
212. How do you handle poison events in Event Hub?
213. How do you maintain event ordering?
214. What is consumer lag?
215. How do you monitor Event Hub processing delays?
216. What is Event Grid Trigger?
217. How does Event Grid deliver events?
218. How do you configure Event Grid retries?
219. How do you configure Event Grid dead-lettering?
220. ⭐ Event Grid vs Event Hub vs Service Bus?
11. Durable Functions
221. ⭐ What are Durable Functions?
222. Why do we need Durable Functions?
223. Azure Functions vs Durable Functions?
224. What is an orchestrator function?
225. What is an activity function?
226. What is a client function?
227. What is an entity function?
228. ⭐ How do Durable Functions maintain state?
229. What is a task hub?
230. What is orchestration history?
231. ⭐ What is orchestration replay?
232. What is deterministic execution?
233. Why should orchestrators avoid DateTime.Now?
234. Why should orchestrators avoid Guid.NewGuid()?
235. Why should orchestrators avoid direct HTTP and database calls?
236. How do you generate deterministic GUIDs?
237. How do you implement durable timers?
238. What is the difference between Task.Delay() and a durable timer?
239. ⭐ What is function chaining?
240. ⭐ What is the Fan-Out/Fan-In pattern?
241. What is the Async HTTP API pattern?
242. What is the Monitor pattern?
243. What is the Human Interaction pattern?
244. What is the Aggregator pattern?
245. How do you raise external events?
246. How do you implement approval workflows?
247. How do you implement activity retries?
248. How do you handle activity exceptions?
249. What is a sub-orchestration?
250. What is ContinueAsNew?
251. What is an eternal orchestration?
252. How do you query orchestration status?
253. How do you terminate an orchestration?
254. How do you suspend and resume orchestration?
255. How do you prevent duplicate orchestrations?
256. How do you manage orchestration versioning?
257. What happens when you deploy updated orchestrator code while instances are running?
258. How do you clean up orchestration history?
259. How do you avoid duplicate logs during replay?
260. ⭐ How do you implement the Saga pattern using Durable Functions?
261. How do you implement compensating transactions?
262. Can activity functions execute more than once?
263. How do you implement idempotent activity functions?
264. What happens if the host crashes during orchestration?
265. 🔥 How do you design a workflow that runs for 30 days?
12. Scaling, Concurrency and Performance
266. ⭐ How does Azure Functions automatically scale?
267. What is horizontal scaling?
268. What is vertical scaling?
269. What is scale-to-zero?
270. ⭐ What is a cold start?
271. What causes cold starts?
272. ⭐ How do you minimize cold starts?
273. What is a warm start?
274. What is target-based scaling?
275. What is dynamic concurrency?
276. What is fixed concurrency?
277. ⭐ What is the difference between concurrency and scaling?
278. How do you enable dynamic concurrency?
279. Which triggers support dynamic concurrency?
280. How do you configure maximum concurrent executions?
281. How do you configure maximum instance count?
282. How does per-function scaling work?
283. Can two functions in the same Function App scale independently?
284. How does trigger type affect scaling?
285. What happens when one function consumes excessive CPU?
286. How do you troubleshoot high memory usage?
287. What is thread pool starvation?
288. How does asynchronous programming improve throughput?
289. Why should you avoid .Result and .Wait()?
290. When should you use Task.WhenAll()?
291. How do you implement bounded parallelism?
292. How do you use SemaphoreSlim inside Azure Functions?
293. Does SemaphoreSlim control concurrency across multiple instances?
294. ⭐ How do you prevent database connection pool exhaustion?
295. How do you prevent outbound socket exhaustion?
296. What is SNAT port exhaustion?
297. How do you optimize dependency initialization?
298. How do you perform load testing?
299. How do you calculate required throughput and instance count?
300. 🔥 How do you prevent Azure Functions from overwhelming downstream services during scale-out?
13. Dependency Injection and .NET Implementation
301. ⭐ How do you implement Dependency Injection in Azure Functions?
302. How do you configure DI in Program.cs?
303. What is FunctionsApplication.CreateBuilder()?
304. What is ConfigureFunctionsWorkerDefaults()?
305. What is ConfigureFunctionsWebApplication()?
306. ⭐ What is the difference between Singleton, Scoped and Transient lifetimes?
307. What is the lifetime of a scoped dependency in Azure Functions?
308. Is a singleton shared across all scaled-out instances?
309. How do you register DbContext?
310. Is EF Core DbContext thread-safe?
311. How do you use IDbContextFactory?
312. How do you implement the Repository pattern?
313. ⭐ How do you configure IHttpClientFactory?
314. How do you reuse Azure SDK clients?
315. How do you register ServiceBusClient?
316. How do you register BlobServiceClient?
317. How do you implement the Options pattern?
318. How do you use IConfiguration?
319. How do you implement custom middleware?
320. What is IFunctionsWorkerMiddleware?
321. How do you implement global exception handling?
322. How do you implement correlation ID middleware?
323. How do you implement custom authentication middleware?
324. How do you use CancellationToken?
325. What happens to running operations when a Function App shuts down?
14. Exception Handling, Retries and Reliability
326. ⭐ How do you handle exceptions in Azure Functions?
327. What happens when an unhandled exception occurs?
328. What are the different retry mechanisms?
329. What is a fixed-delay retry?
330. What is exponential backoff?
331. What is jitter?
332. ⭐ What is the difference between runtime retries, trigger retries and application retries?
333. Which triggers support function-level retry policies?
334. How do you configure retry policies using attributes?
335. How do you implement retries using Polly?
336. When should you avoid retries?
337. How do you avoid retry storms?
338. ⭐ How do you implement the Circuit Breaker pattern?
339. How do you implement the Bulkhead pattern?
340. How do you implement timeout policies?
341. What is graceful degradation?
342. ⭐ What is idempotency?
343. How do you generate an idempotency key?
344. How do you handle duplicate HTTP requests?
345. How do you prevent duplicate database inserts?
346. How do you implement the Transactional Outbox pattern?
347. How do you implement the Inbox pattern?
348. What is at-least-once delivery?
349. Is exactly-once business processing possible?
350. 🔥 How do you guarantee that a payment is processed only once despite multiple function executions?
15. Security, Entra ID and Managed Identity
351. ⭐ How do you secure Azure Functions?
352. What is App Service Authentication (Easy Auth)?
353. How do you integrate Microsoft Entra ID?
354. How do you validate JWT tokens?
355. How do you implement role-based authorization?
356. How do you implement scope-based authorization?
357. Function keys vs Entra ID authentication?
358. ⭐ What is Managed Identity?
359. System-assigned vs user-assigned Managed Identity?
360. How do you enable Managed Identity for a Function App?
361. How do you use DefaultAzureCredential?
362. How do you access Azure SQL without a password?
363. How do you access Service Bus without a connection string?
364. How do you access Blob Storage without account keys?
365. ⭐ How do you integrate Azure Key Vault?
366. What are Key Vault references?
367. How does Key Vault secret rotation work?
368. ⭐ If a Key Vault secret changes, when does the Function App pick up the new value?
369. What is the difference between refreshing Key Vault references and restarting a Function App?
370. How do you authenticate one Function App with another?
371. How do you implement service-to-service authentication?
372. How do you restrict inbound IP addresses?
373. How do you disable public network access?
374. How do you prevent sensitive information from appearing in logs?
375. How do you implement least-privilege access?
16. Networking
376. ⭐ What is VNet integration?
377. What is a Private Endpoint?
378. ⭐ Private Endpoint vs VNet integration?
379. What is a Service Endpoint?
380. Private Endpoint vs Service Endpoint?
381. How do you connect a Function App to a private Azure SQL server?
382. How do you access a private storage account?
383. How do you access an on-premises database?
384. What is Private DNS Zone?
385. How do you troubleshoot private DNS resolution?
386. What is Route All?
387. How do you configure a static outbound IP address?
388. What is a NAT Gateway?
389. How do you route outbound traffic through Azure Firewall?
390. How do you integrate API Management with a private Function App?
391. What happens when the host storage account is network-restricted?
392. How does network isolation affect trigger-based scaling?
393. How do you troubleshoot outbound connection timeouts?
394. How do you restrict access to only internal applications?
395. How do you design a completely private Function App architecture?
17. Configuration, Deployment and CI/CD
396. ⭐ What is the difference between host.json and local.settings.json?
397. How do you manage environment-specific configurations?
398. How do you override host.json settings using application settings?
399. What happens when an application setting changes?
400. Does changing application settings restart a Function App?
401. How do you implement Azure App Configuration?
402. How do you implement feature flags?
403. How do you refresh configuration dynamically?
404. What are the different deployment methods?
405. What is ZIP deployment?
406. What is Run From Package?
407. What is remote build?
408. How do you deploy Azure Functions using Azure DevOps?
409. How do you deploy using GitHub Actions?
410. What are deployment slots?
411. ⭐ How do you achieve zero-downtime deployment?
412. What happens during a deployment slot swap?
413. How do you prevent staging slots from processing production messages?
414. How do you roll back a failed deployment
