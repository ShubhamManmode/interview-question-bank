1. Microsoft Entra ID Fundamentals
1. ⭐ What is Microsoft Entra ID?
2. What is the difference between Azure AD and Microsoft Entra ID?
3. ⭐ What is the difference between Active Directory and Entra ID?
4. What is Identity and Access Management (IAM)?
5. ⭐ What is authentication vs authorization?
6. What is an identity provider (IdP)?
7. What is a security principal?
8. What is a tenant in Entra ID?
9. ⭐ What is the difference between a tenant, directory and subscription?
10. Can a tenant have multiple Azure subscriptions?
11. Can an Azure subscription belong to multiple tenants simultaneously?
12. What is a directory ID?
13. What is an object ID?
14. What is a client ID?
15. ⭐ What is the difference between client ID, object ID and tenant ID?
16. What is a User Principal Name (UPN)?
17. What is a verified domain?
18. What is workforce identity?
19. What is workload identity?
20. What are the different Microsoft Entra ID licensing tiers?
2. App Registration and Enterprise Applications
21. ⭐ What is App Registration?
22. ⭐ What is an Enterprise Application?
23. ⭐ What is the difference between App Registration and Enterprise Application?
24. ⭐ What is a service principal?
25. What is an application object?
26. What is the relationship between an application object and a service principal?
27. Can an application have multiple service principals?
28. Can multiple applications share a client ID?
29. What is an application manifest?
30. What is a redirect URI?
31. Why do we need a redirect URI?
32. What happens when a redirect URI does not match?
33. What is a logout URL?
34. What is an Application ID URI?
35. ⭐ What is the purpose of Expose an API?
36. What are supported account types?
37. ⭐ What is a single-tenant application?
38. ⭐ What is a multitenant application?
39. How do you convert a single-tenant application into a multitenant application?
40. What is the difference between public and confidential clients?
41. Why is an Angular application considered a public client?
42. What is a client secret?
43. What is certificate-based client authentication?
44. ⭐ Client secret vs certificate vs federated credentials?
45. How do you rotate application credentials without downtime?
3. OAuth 2.0 and OpenID Connect
46. ⭐ What is OAuth 2.0?
47. ⭐ What is OpenID Connect (OIDC)?
48. ⭐ What is the difference between OAuth 2.0 and OIDC?
49. Why do we need OIDC when OAuth 2.0 already exists?
50. What are the different actors in OAuth 2.0?
51. What is a resource owner?
52. What is an authorization server?
53. What is a resource server?
54. What is an authorization endpoint?
55. What is a token endpoint?
56. What is the UserInfo endpoint?
57. ⭐ What is an authorization code?
58. ⭐ Explain the Authorization Code Flow step by step.
59. ⭐ What is PKCE?
60. Why is PKCE required for SPAs?
61. What is a code verifier?
62. What is a code challenge?
63. What is the purpose of the state parameter?
64. What is the purpose of the nonce parameter?
65. ⭐ What is the difference between state and nonce?
66. What is the OIDC discovery document?
67. What is the purpose of .well-known/openid-configuration?
68. What is the difference between OAuth 2.0 and SAML?
69. What is the difference between OIDC and SAML?
70. What is the difference between the Microsoft identity platform v1.0 and v2.0 endpoints?
4. OAuth 2.0 Authentication Flows
71. ⭐ What are the different OAuth 2.0 grant types and authentication flows?
72. ⭐ What is Authorization Code Flow with PKCE?
73. ⭐ What is Client Credentials Flow?
74. ⭐ What is On-Behalf-Of (OBO) Flow?
75. What is Device Authorization Flow?
76. What is Implicit Flow?
77. Why should modern applications avoid Implicit Flow?
78. What is Resource Owner Password Credentials (ROPC) Flow?
79. Why is ROPC discouraged?
80. What is Refresh Token Flow?
81. What is Hybrid Flow?
82. ⭐ Which authentication flow should Angular use?
83. Which authentication flow should an ASP.NET Core MVC application use?
84. ⭐ Which authentication flow should a background service use?
85. Which authentication flow should a console application use?
86. Which authentication flow should a mobile application use?
87. ⭐ Which flow should be used for microservice-to-microservice communication?
88. Which flow should be used when an API calls another API on behalf of a user?
89. Can Client Credentials Flow return a refresh token?
90. Can Authorization Code Flow work without a client secret?
5. Access Tokens, ID Tokens and Refresh Tokens
91. ⭐ What is an access token?
92. ⭐ What is an ID token?
93. ⭐ What is a refresh token?
94. ⭐ What is the difference between access, ID and refresh tokens?
95. Can an ID token be used to authorize Web API requests?
96. What is JWT?
97. Explain the structure of a JWT.
98. What is the JWT header?
99. What is the JWT payload?
100. What is a JWT signature?
101. ⭐ Is a JWT encrypted or encoded?
102. What is the difference between JWS and JWE?
103. ⭐ How does an API validate an access token?
104. Where does an API obtain signing public keys?
105. What is JWKS?
106. What is the purpose of the kid header?
107. How does signing key rotation work?
108. Does an API need to contact Entra ID for every request?
109. ⭐ What happens when an access token expires?
110. What determines access token lifetime?
111. What determines refresh token lifetime?
112. How does refresh token renewal work?
113. ⭐ How do you revoke user sessions?
114. Can an already-issued access token be invalidated immediately?
115. What is Continuous Access Evaluation (CAE)?
116. What is clock skew in token validation?
117. How do you handle concurrent token refresh requests?
118. What is a bearer token?
119. What is a proof-of-possession token?
120. What is the difference between token expiration and session expiration?
6. JWT Claims
121. ⭐ What are claims?
122. What are standard and custom claims?
123. What is the iss claim?
124. What is the aud claim?
125. What is the sub claim?
126. What is the oid claim?
127. What is the tid claim?
128. What is the exp claim?
129. What is the iat claim?
130. What is the nbf claim?
131. ⭐ What is the difference between scp and roles?
132. What are the azp and appid claims?
133. What is the amr claim?
134. What is the acr claim?
135. What is the groups claim?
136. ⭐ What is the difference between oid and sub?
137. ⭐ Which claim should be used as a unique user identifier in a database?
138. Why should email addresses be avoided as permanent user identifiers?
139. How do you add optional claims to a token?
140. What happens when a user belongs to too many groups to fit in a token?
7. API Permissions, Scopes and Consent
141. ⭐ What are API permissions?
142. ⭐ What are delegated permissions?
143. ⭐ What are application permissions?
144. ⭐ What is the difference between delegated and application permissions?
145. What is a scope?
146. How do you create a custom scope?
147. What is access_as_user?
148. ⭐ What is the .default scope?
149. What is the openid scope?
150. What is the profile scope?
151. What is the email scope?
152. What is the offline_access scope?
153. ⭐ What is admin consent?
154. What is user consent?
155. What is incremental consent?
156. What is static consent?
157. What is dynamic consent?
158. How do you revoke application consent?
159. What is a pre-authorized client application?
160. Can one access token be used for multiple APIs with different audiences?
161. Can application permissions work without a signed-in user?
162. How do you restrict an API to specific client applications?
163. How do you implement least-privilege access?
164. What is the difference between requested and granted permissions?
165. What happens when a permission is removed while a token is still valid?
8. Roles, Groups and Authorization
166. ⭐ What is Role-Based Access Control (RBAC)?
167. ⭐ What is the difference between Azure RBAC and Entra directory roles?
168. What are App Roles?
169. ⭐ What is the difference between App Roles and scopes?
170. What is the difference between App Roles and security groups?
171. How do you create an App Role?
172. How do you assign App Roles to users?
173. How do you assign App Roles to applications?
174. How do you implement Admin, Manager and Employee roles?
175. What is a security group?
176. What is a Microsoft 365 group?
177. What is dynamic group membership?
178. What is nested group membership?
179. What is a custom Azure role?
180. What is Attribute-Based Access Control (ABAC)?
181. ⭐ What is claims-based authorization?
182. ⭐ What is policy-based authorization?
183. How do you implement resource-based authorization?
184. How do you implement hierarchical role authorization?
185. How do you enforce organization-level data access?
186. How do you handle permissions that change frequently?
187. Should business permissions be stored in Entra ID or an application database?
188. How do you combine database permissions with token claims?
189. What does the Enterprise Application's assignment-required setting do?
190. How do you implement deny-by-default authorization?
9. Single Sign-On (SSO)
191. ⭐ What is Single Sign-On?
192. ⭐ How does SSO work internally?
193. What is the difference between SSO and OAuth?
194. What is the difference between SSO and federation?
195. What is an identity provider session?
196. What is an application session?
197. ⭐ How does SSO work between two Angular applications?
198. How does SSO work between applications with different client IDs?
199. How does SSO work across different domains?
200. ⭐ How do you implement SSO between applications registered in different Entra tenants?
201. Can two applications share the same App Registration?
202. Should two applications share the same access token?
203. What is silent authentication?
204. What is prompt=none?
205. What is prompt=login?
206. What is prompt=select_account?
207. What is login_hint?
208. How do browser cookie restrictions affect SSO?
209. ⭐ What is Single Logout (SLO)?
210. What is front-channel logout?
211. How do you log a user out of multiple applications?
212. What happens when a user logs out of one application?
213. How do you force reauthentication?
214. Why might SSO work in one browser but fail in another?
215. How do you troubleshoot repeated login prompts?
10. Managed Identity and Workload Identity
216. ⭐ What is Managed Identity?
217. ⭐ What is System-Assigned Managed Identity?
218. ⭐ What is User-Assigned Managed Identity?
219. ⭐ What is the difference between system-assigned and user-assigned identities?
220. What happens to a managed identity when its Azure resource is deleted?
221. Can multiple Azure resources share a managed identity?
222. Can a resource have multiple managed identities?
223. ⭐ Managed Identity vs Service Principal?
224. Managed Identity vs Client Credentials Flow?
225. How does Managed Identity obtain an access token?
226. What is Azure Instance Metadata Service (IMDS)?
227. ⭐ How does DefaultAzureCredential work?
228. What is ManagedIdentityCredential?
229. What is ClientSecretCredential?
230. What is ClientCertificateCredential?
231. How does authentication work during local development?
232. How do you access Azure Key Vault using Managed Identity?
233. ⭐ How do you connect Azure SQL using Managed Identity?
234. How do you access Azure Blob Storage without connection strings?
235. How do you authenticate Azure Service Bus using Managed Identity?
236. How do you authenticate an Azure Function with another API?
237. What is workload identity federation?
238. ⭐ How does AKS Workload Identity work?
239. How do you authenticate GitHub Actions with Azure without client secrets?
240. How do you implement secretless authentication in Azure DevOps?
11. ASP.NET Core Web API Implementation
241. ⭐ How do you integrate Entra ID authentication into ASP.NET Core Web API?
242. What NuGet packages are required?
243. What is Microsoft.Identity.Web?
244. What is Microsoft.Identity.Client?
245. What is Microsoft.AspNetCore.Authentication.JwtBearer?
246. ⭐ What is the difference between AddAuthentication() and AddAuthorization()?
247. What is AddJwtBearer()?
248. What is AddMicrosoftIdentityWebApi()?
249. What is the difference between AddMicrosoftIdentityWebApi() and AddMicrosoftIdentityWebApp()?
250. ⭐ Why should UseAuthentication() execute before UseAuthorization()?
251. How does authentication middleware work internally?
252. What is ClaimsPrincipal?
253. How do you retrieve the logged-in user's object ID?
254. How do you retrieve the tenant ID from a token?
255. How do you retrieve roles and scopes from a token?
256. ⭐ How does the [Authorize] attribute work?
257. What is [AllowAnonymous]?
258. How do you implement [Authorize(Roles = "Admin")]?
259. How do you implement custom authorization policies?
260. What is IAuthorizationRequirement?
261. What is AuthorizationHandler<TRequirement>?
262. How do you validate scopes using [RequiredScope]?
263. How do you validate application permissions?
264. ⭐ How do you validate issuer, audience, lifetime and signing keys?
265. How do you configure multiple authentication schemes?
266. How do you support multiple Entra tenants in a single API?
267. How do you implement a custom JwtBearerEvents handler?
268. ⭐ What is the difference between HTTP 401 and 403?
269. How do you return a custom unauthorized response?
270. How do you integrate Entra authentication with Swagger?
271. How do you test a protected API using Postman?
272. How do you protect Minimal APIs?
273. How do you implement authentication in SignalR?
274. How do you secure gRPC services using Entra ID?
275. How do you unit-test and integration-test authorization policies?
12. Angular and MSAL Implementation
276. ⭐ What is MSAL?
277. What is the difference between MSAL and ADAL?
278. How do you integrate Entra ID into Angular?
279. What is @azure/msal-angular?
280. What is @azure/msal-browser?
281. What is PublicClientApplication?
282. ⭐ What is MsalGuard?
283. ⭐ What is MsalInterceptor?
284. What is MsalBroadcastService?
285. What is protectedResourceMap?
286. ⭐ What is the difference between loginPopup() and loginRedirect()?
287. What is handleRedirectPromise()?
288. ⭐ How does acquireTokenSilent() work?
289. When should you use acquireTokenPopup()?
290. When should you use acquireTokenRedirect()?
291. How does MSAL manage token caching?
292. ⭐ Local storage vs session storage vs memory storage?
293. What happens to authentication when a page is refreshed?
294. How do you handle multiple logged-in accounts?
295. How do you set the active account?
296. How do you handle token expiration in Angular?
297. How do you implement role-based routing?
298. How do you hide UI components based on permissions?
299. Why is frontend authorization insufficient to protect backend data?
300. How do you call multiple protected APIs with different scopes?
301. How do you avoid multiple simultaneous login redirects?
302. How do you resolve interaction_in_progress errors?
303. How do you handle InteractionRequiredAuthError?
304. How do you implement logout in Angular?
305. How do you implement the Backend-for-Frontend (BFF) authentication pattern?
13. Microservices and Distributed Authentication
306. ⭐ How do you implement centralized authentication in microservices?
307. ⭐ Should authentication happen at the API Gateway or individual microservices?
308. Should every microservice validate access tokens?
309. How do you implement authorization at the API Gateway?
310. ⭐ How do you validate Entra tokens in Azure API Management?
311. What is the validate-jwt policy?
312. What is the validate-azure-ad-token policy?
313. How do you propagate user identity between microservices?
314. ⭐ What is the difference between token forwarding and OBO Flow?
315. How do you implement OBO Flow in ASP.NET Core?
316. How does API A obtain a token for API B?
317. Can API A directly forward its access token to API B?
318. How do you handle different API audiences?
319. How do you implement service-to-service authentication without user context?
320. How do you authenticate asynchronous message consumers?
321. Should access tokens be stored in Azure Service Bus messages?
322. How do you maintain user context in event-driven architecture?
323. How do you handle authentication in long-running background jobs?
324. How do you implement distributed token caching using Redis?
325. How do you prevent unnecessary token acquisition calls?
326. How do you avoid a token refresh stampede?
327. How do you secure internal APIs from direct unauthorized access?
328. How do you combine mTLS and OAuth authentication?
329. How do you implement Zero Trust architecture in microservices?
330. How do you handle an Entra ID outage in a distributed system?
14. Multitenancy and External Identities
331. ⭐ What is multitenant authentication?
332. What is the difference between single-tenant and multitenant SaaS?
333. How do you register a multitenant SaaS application?
334. ⭐ What is the difference between common, organizations and tenant-specific authorities?
335. What is the consumers authority?
336. How do you validate tokens from multiple tenants?
337. ⭐ How do you restrict access to selected tenants?
338. How do you onboard a new customer tenant?
339. How does customer admin consent work?
340. What happens when an external organization grants consent?
341. How do you isolate customer data in a multitenant application?
342. How do you map Entra tenants to internal organizations?
343. What is a home tenant?
344. What is a resource tenant?
345. ⭐ What is Microsoft Entra B2B collaboration?
346. What is a guest user?
347. What is the difference between a member and a guest?
348. What is cross-tenant access configuration?
349. What is cross-tenant synchronization?
350. What is B2B Direct Connect?
351. What is Microsoft Entra External ID?
352. What is Azure AD B2C?
353. What is the difference between workforce and external tenants?
354. How do you implement social login using Google or Facebook?
355. How do you design authentication for both internal employees and external customers?
15. MFA, Conditional Access and Identity Security
356. ⭐ What is Multi-Factor Authentication (MFA)?
357. What authentication methods does Entra ID support?
358. What is passwordless authentication?
359. What is Microsoft Authenticator?
360. What are FIDO2 security keys and passkeys?
361. What is Windows Hello for Business?
362. What is a Temporary Access Pass?
363. ⭐ What is Conditional Access?
364. How does Conditional Access work internally?
365. What are Conditional Access signals?
366. What are grant controls and session controls?
367. How do you enforce MFA for a specific application?
368. How do you restrict access based on geographic location?
369. How do you restrict access to compliant devices?
370. What are named locations?
371. What is sign-in frequency?
372. What is authentication strength?
373. ⭐ What is Microsoft Entra ID Protection?
374. What is the difference between user risk and sign-in risk?
375. What are risky users?
376. What are security defaults?
377. What is the difference between security defaults and Conditional Access?
378. What is a break-glass account?
379. What is a claims challenge?
380. How does an application handle a step-up authentication requirement?
16. Microsoft Graph API
381. ⭐ What is Microsoft Graph API?
382. How do you integrate Microsoft Graph into .NET?
383. How do you obtain an access token for Microsoft Graph?
384. How do you retrieve the logged-in user's profile?
385. What is the difference between /me and /users/{id}?
386. How do you retrieve all users in a tenant?
387. How do you retrieve user group memberships?
388. How do you retrieve transitive group memberships?
389. How do you create a user programmatically?
390. How do you invite an external guest user?
391. How do you assign users to groups programmatically?
392. How do you assign App Roles using Microsoft Graph?
393. How do you disable a user account?
394. How do you revoke user sign-in sessions?
395. How do you retrieve profile photos?
396. How do you handle Microsoft Graph pagination?
397. How do you handle Microsoft Graph throttling?
398. What are delta queries?
399. What are Microsoft Graph change notifications?
400. How do you synchronize Entra users with an application database?
17. Identity Governance and Hybrid Identity
401. What is Microsoft Entra Identity Governance?
402. ⭐ What is Privileged Identity Management (PIM)?
403. What is Just-in-Time privileged access?
404. What is the difference between eligible and active role assignments?
405. What are access reviews?
406. What is entitlement management?
407. What is an access package?
408. What are lifecycle workflows?
409. What is automated user provisioning?
410. What is SCIM?
411. How do you implement SCIM provisioning in a SaaS application?
412. What is hybrid identity?
413. What is Microsoft Entra Connect Sync?
414. What is Microsoft Entra Cloud Sync?
415. What is Password Hash Synchronization?
416. What is Pass-through Authentication?
417. What is Active Directory Federation Services (AD FS)?
418. What is Seamless SSO?
419. What is Microsoft Entra Join?
420. What is the difference between Entra registered, Entra joined and hybrid joined devices?
18. Troubleshooting and Production Issues
421. ⭐ Why does an API return 401 even when an access token is provided?
422. Why does an API return 403 after successful authentication?
423. How do you troubleshoot an invalid audience error?
424. How do you troubleshoot an invalid issuer error?
425. How do you troubleshoot a token signature validation failure?
426. Why are roles missing from an access token?
427. Why is the scp claim missing from a token?
428. Why is a group membership missing from a token?
429. Why does authentication work locally but fail after Azure deployment?
430. How do you troubleshoot redirect URI mismatch errors?
431. What causes AADSTS50011?
432. What causes AADSTS7000215?
433. What causes AADSTS7000222?
434. What causes AADSTS65001?
435. What causes AADSTS50020?
436. What causes AADSTS700016?
437. How do you troubleshoot an expired client secret?
438. How do you debug silent token acquisition failures?
439. How do you troubleshoot infinite authentication redirect loops?
440. How do you troubleshoot Managed Identity permission failures?
441. Why does a role assignment take time to become effective?
442. How do you troubleshoot Conditional Access failures?
443. How do you use Entra sign-in logs?
444. What is the difference between audit logs and sign-in logs?
445. How do you correlate authentication errors using correlation IDs?
19. Real-World Scenario-Based Questions
These are particularly important for senior-level interviews.
Scenario 1 — SSO across two applications
446. ⭐ You have two Angular applications and two .NET APIs registered in the same tenant. How do you implement SSO?
447. ⭐ Both Angular applications are registered in different Entra tenants. How do you implement SSO without asking users to enter credentials twice?
448. A user logs out of Application A. How do you ensure Application B also ends its session?
Scenario 2 — Microservice authentication
449. ⭐ An Angular application calls Order API, which calls Payment API. How do you preserve the logged-in user's identity?
450. Payment API calls Notification API without requiring user context. Which authentication mechanism would you use?
451. Order API successfully validates a token, but Payment API rejects the same token. Why?
Scenario 3 — Immediate permission revocation
452. ⭐ An administrator removes a user's Admin role, but their access token is valid for another 45 minutes. How do you enforce the change immediately?
453. An employee leaves the organization. How do you prevent further access to all applications?
454. How do you implement immediate application-level session revocation across multiple microservice instances?
Scenario 4 — Azure resource authentication
455. ⭐ An Azure App Service needs access to Azure SQL, Key Vault, Blob Storage and Service Bus. How do you implement authentication without storing passwords?
456. You have 20 Azure Functions requiring identical permissions. Which managed identity strategy would you choose?
457. How do developers access Azure resources locally without sharing production credentials?
Scenario 5 — Multitenant SaaS
458. ⭐ You are building a SaaS product for 1,000 organizations. Each organization has its own Entra tenant. How do you design authentication?
459. How do you prevent Tenant A from accessing Tenant B's data?
460. How do you allow only paying customer organizations to access the application?
461. How do you support customers who do not have Entra ID?
Scenario 6 — Scalability and availability
462. ⭐ Your API receives 100,000 requests per second. How do you validate JWTs efficiently?
463. Entra ID becomes temporarily unavailable. What happens to existing authenticated users?
464. How do you handle signing key rotation without API downtime?
465. How do you implement highly available distributed token caching?
Scenario 7 — Security
466. A user's access token is accidentally exposed in application logs. What actions do you take?
467. How do you prevent cross-site scripting from exposing browser tokens?
468. How do you protect cookie-based authentication against CSRF?
469. How do you prevent tokens intended for another application from being accepted?
470. How do you prevent unauthorized client applications from accessing your API?
20. Architect-Level System Design Questions
471. ⭐ Design an enterprise authentication system using Angular, .NET Core and Entra ID.
472. Design an SSO solution for 50 enterprise applications.
473. Design authentication for a multitenant Expense Management SaaS platform.
474. Design a centralized authorization service for 100 microservices.
475. Design a system supporting both RBAC and ABAC.
476. Design authentication for web, mobile and desktop applications.
477. Design a secretless authentication architecture for Azure workloads.
478. Design a cross-tenant authentication architecture.
479. Design an authentication architecture using Azure API Management and AKS.
480. Design a centralized user provisioning and deprovisioning system.
481. Design a system supporting real-time permission changes.
482. Design a secure authentication system for long-running workflows.
483. Design authentication for third-party API integrations.
484. Design a Zero Trust architecture using Microsoft Entra ID.
485. Design authentication for a global, multi-region SaaS application.
21. Hands-on Coding and Implementation Tasks
486. Create an App Registration for an Angular application.
487. Create a separate App Registration for a .NET Web API.
488. Expose a custom API scope.
489. Implement Angular authentication using MSAL.
490. Protect Angular routes using MsalGuard.
491. Attach access tokens using MsalInterceptor.
492. Implement JWT authentication in ASP.NET Core.
493. Implement scope-based authorization.
494. Implement role-based and policy-based authorization.
495. Implement Client Credentials Flow using C#.
496. Implement On-Behalf-Of Flow using C#.
497. Implement Azure Key Vault access using Managed Identity.
498. Implement multitenant token validation.
499. Implement SSO between two Angular applications.
500. Build an end-to-end authentication system using Angular, .NET, API Management, Entra ID and Azure SQL.
