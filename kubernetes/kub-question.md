# Kubernetes Interview Questions

## 1. Kubernetes Fundamentals

1. ⭐ **What is Kubernetes?**
2. Why do we need Kubernetes?
3. What problems does Kubernetes solve?
4. ⭐ **Docker vs Kubernetes?**
5. Docker Compose vs Kubernetes?
6. What is container orchestration?
7. What is a Kubernetes cluster?
8. What is a Node?
9. ⭐ **What is a Pod?**
10. Why does Kubernetes use Pods instead of directly managing containers?
11. Can a Pod contain multiple containers?
12. What is a Kubernetes object?
13. What is a Kubernetes resource?
14. What is a Namespace?
15. What is kubectl?
16. What is a kubeconfig file?
17. What is a Kubernetes context?
18. What is a YAML manifest?
19. ⭐ **Declarative vs imperative deployment?**
20. What is the difference between desired state and actual state?
21. What is self-healing in Kubernetes?
22. What is reconciliation in Kubernetes?
23. What is the difference between spec and status?
24. What are labels and annotations?
25. ⭐ **What are selectors, and why are they important?**

---

## 2. Kubernetes Architecture

26. ⭐ **Explain Kubernetes architecture.**
27. What is the Control Plane?
28. What is a Worker Node?
29. ⭐ **What is the responsibility of the API Server?**
30. ⭐ **What is etcd?**
31. What information is stored in etcd?
32. What happens if etcd becomes unavailable?
33. ⭐ **What is the Kubernetes Scheduler?**
34. How does the Scheduler select a Node?
35. What is the Controller Manager?
36. What is the Cloud Controller Manager?
37. ⭐ **What is kubelet?**
38. What is kube-proxy?
39. What is a container runtime?
40. What is containerd?
41. What is CRI (Container Runtime Interface)?
42. What is CNI (Container Network Interface)?
43. What is CSI (Container Storage Interface)?
44. 🔥 **What happens internally when you execute kubectl apply -f deployment.yaml?**
45. 🔥 **What happens to existing applications when the Control Plane becomes unavailable?**

### Architecture Overview

```text
Control Plane
  ├── API Server
  ├── etcd
  ├── Scheduler
  └── Controller Manager

Worker Node 1
  ├── kubelet
  ├── Container Runtime
  ├── Pod A
  └── Pod B

Worker Node 2
  ├── kubelet
  ├── Container Runtime
  ├── Pod C
  └── Pod D

kubectl / CI-CD  --->  API Server
```

---

## 3. Pods and Container Lifecycle

46. ⭐ **Explain the Pod lifecycle.**
47. What are the different Pod phases?
48. What is the difference between Pending, Running, Succeeded and Failed?
49. What is the difference between Pod phase and container state?
50. ⭐ **What happens when a container crashes?**
51. What happens when a Pod is deleted?
52. What happens when a Node crashes?
53. What is a restart policy?
54. What is the difference between Always, OnFailure and Never?
55. ⭐ **What is CrashLoopBackOff?**
56. What is ImagePullBackOff?
57. What is ErrImagePull?
58. What is OOMKilled?
59. What is a multi-container Pod?
60. ⭐ **What is an Init Container?**
61. ⭐ **What is the Sidecar Pattern?**
62. What is the Ambassador Pattern?
63. What is the Adapter Pattern in Kubernetes?
64. How do containers communicate inside the same Pod?
65. Can containers in the same Pod share storage?
66. Can two containers inside the same Pod use the same port?
67. What are lifecycle hooks?
68. What are postStart and preStop?
69. ⭐ **What is terminationGracePeriodSeconds?**
70. 🔥 **How does graceful shutdown work when Kubernetes terminates a Pod?**

---

## 4. Deployments and Workload Management

71. ⭐ **What is a ReplicaSet?**
72. ⭐ **What is a Deployment?**
73. What is the difference between Pod, ReplicaSet and Deployment?
74. How does a Deployment maintain the desired number of replicas?
75. What happens when you manually delete a Pod managed by a Deployment?
76. What happens when you manually modify a Deployment-managed Pod?
77. ⭐ **What is a StatefulSet?**
78. ⭐ **Deployment vs StatefulSet?**
79. Why does a StatefulSet provide stable network identities?
80. What is a DaemonSet?
81. Deployment vs DaemonSet?
82. Where would you use a DaemonSet?
83. What is a Kubernetes Job?
84. What is a CronJob?
85. Job vs CronJob?
86. How do you prevent overlapping CronJob executions?
87. What are backoffLimit and activeDeadlineSeconds?
88. What is a static Pod?
89. What are owner references?
90. 🔥 **Which workload type would you choose for a Web API, background worker, database and logging agent?**

---

## 5. Services and Networking

91. ⭐ **What is a Kubernetes Service?**
92. Why do we need a Service when every Pod has an IP address?
93. ⭐ **What are the different types of Services?**
94. What is ClusterIP?
95. What is NodePort?
96. What is LoadBalancer?
97. What is ExternalName?
98. ⭐ **ClusterIP vs NodePort vs LoadBalancer?**
99. What is a Headless Service?
100. What is an EndpointSlice?
101. How does a Service discover Pods?
102. What happens when Service selectors do not match Pod labels?
103. ⭐ **How does service discovery work in Kubernetes?**
104. What is CoreDNS?
105. How does a Pod resolve another Service by name?
106. How do Pods communicate across different namespaces?
107. How do Pods communicate across different Nodes?
108. ⭐ **How does Kubernetes load balancing work internally?**
109. Does Kubernetes balance individual HTTP requests or network connections?
110. What is session affinity?
111. What is the difference between port, targetPort and nodePort?
112. What is the difference between internal and external load balancing?
113. What is externalTrafficPolicy?
114. What is a NetworkPolicy?
115. How do you restrict communication between microservices?
116. What is Pod CIDR?
117. What is Service CIDR?
118. What is the difference between Layer 4 and Layer 7 load balancing?
119. 🔥 **Why might one Pod receive more traffic than other replicas?**
120. 🔥 **How does Kubernetes handle long-lived HTTP, gRPC and WebSocket connections?**

---

## 6. Ingress, Gateway API and Traffic Management

121. ⭐ **What is Kubernetes Ingress?**
122. What is an Ingress Controller?
123. ⭐ **Ingress vs Ingress Controller?**
124. Ingress vs LoadBalancer Service?
125. How does path-based routing work?
126. How does host-based routing work?
127. How do you expose multiple microservices through a single public IP?
128. How do you configure HTTPS?
129. What is TLS termination?
130. What is end-to-end TLS?
131. What is cert-manager?
132. What is Kubernetes Gateway API?
133. What are GatewayClass, Gateway and HTTPRoute?
134. ⭐ **Gateway API vs Ingress?**
135. What is the difference between an API Gateway and Kubernetes Ingress?
136. How do you implement rate limiting?
137. How do you configure request timeouts?
138. How do you configure traffic splitting?
139. What is a service mesh?
140. 🔥 **When would you use Istio or Linkerd?**
Typical request flow

ClientExternal Load BalancerIngress or Gateway ProxyOrder ServicePayment ServiceOrder Pod 1Order Pod 2Payment Pod 1Payment Pod 2/orders/payments

## 7. ConfigMaps, Secrets and Configuration

141. ⭐ **What is a ConfigMap?**
142. ⭐ **What is a Kubernetes Secret?**
143. ConfigMap vs Secret?
144. How do you inject configuration through environment variables?
145. How do you mount configuration as files?
146. What is the difference between env and envFrom?
147. ⭐ **What happens when a ConfigMap is updated?**
148. Do existing Pods automatically receive updated environment variables?
149. What happens when a mounted Secret is updated?
150. ⭐ **Are Kubernetes Secrets encrypted by default?**
151. What is the difference between Base64 encoding and encryption?
152. How do you protect Secrets stored in etcd?
153. How do you manage configuration across Dev, QA and Production?
154. How do you integrate Azure Key Vault with Kubernetes?
155. What is the Secrets Store CSI Driver?
156. What is External Secrets Operator?
157. ⭐ **How do you rotate database credentials without downtime?**
158. How do you trigger a Deployment rollout after configuration changes?
159. How do you manage appsettings.json in Kubernetes?
160. 🔥 **How do you implement dynamic configuration refresh in an ASP.NET Core application?**

---

## 8. Health Checks and Self-Healing

161. ⭐ **What is a Liveness Probe?**
162. ⭐ **What is a Readiness Probe?**
163. ⭐ **What is a Startup Probe?**
164. What is the difference between all three probes?
165. What happens when a Liveness Probe fails?
166. What happens when a Readiness Probe fails?
167. What happens when a Startup Probe fails?
168. What is initialDelaySeconds?
169. What is periodSeconds?
170. What is timeoutSeconds?
171. What is failureThreshold?
172. What is successThreshold?
173. What are HTTP, TCP, gRPC and exec probes?
174. How do you implement health checks in ASP.NET Core?
175. ⭐ **Should a Liveness Probe check database connectivity?**
176. Should a Readiness Probe check downstream dependencies?
177. How do you configure probes for slow-starting applications?
178. What happens when all Pods become unready?
179. 🔥 **Can incorrect health checks cause a cascading failure?**
180. 🔥 **How do you prevent traffic from reaching a Pod before initialization completes?**

---

## 9. Resource Management

181. ⭐ **What are CPU and memory requests?**
182. ⭐ **What are CPU and memory limits?**
183. Requests vs limits?
184. What does 100m, 500m and 1000m CPU mean?
185. What is the difference between Mi, Gi, MB and GB?
186. How does Kubernetes use resource requests during scheduling?
187. ⭐ **What happens when a container exceeds its CPU limit?**
188. ⭐ **What happens when a container exceeds its memory limit?**
189. What is CPU throttling?
190. What is an Out-of-Memory kill?
191. What happens if resource requests and limits are not configured?
192. What is a ResourceQuota?
193. What is a LimitRange?
194. ⭐ **What are Kubernetes QoS classes?**
195. What is Guaranteed QoS?
196. What is Burstable QoS?
197. What is BestEffort QoS?
198. What is Pod eviction?
199. What are MemoryPressure and DiskPressure?
200. 🔥 **How do you determine appropriate CPU and memory resources for a .NET API?**

---

## 10. Autoscaling and Performance

201. ⭐ **What is Horizontal Pod Autoscaler (HPA)?**
202. ⭐ **How does HPA work internally?**
203. How does HPA calculate the desired replica count?
204. What is Metrics Server?
205. Why are resource requests important for utilization-based HPA?
206. How do you configure minimum and maximum replicas?
207. What is an HPA stabilization window?
208. How do you prevent frequent scaling up and down?
209. Can HPA scale based on memory?
210. Can HPA scale based on HTTP requests?
211. What are custom and external metrics?
212. ⭐ **What is Vertical Pod Autoscaler (VPA)?**
213. HPA vs VPA?
214. ⭐ **What is Cluster Autoscaler?**
215. HPA vs Cluster Autoscaler?
216. What happens when HPA creates Pods but Nodes have insufficient resources?
217. ⭐ **What is KEDA?**
218. KEDA vs HPA?
219. How does KEDA support scaling to zero?
220. How do you scale workers based on Azure Service Bus queue depth?
221. How do you scale based on Kafka consumer lag?
222. What is a ScaledObject?
223. What is a ScaledJob?
224. How do you prevent autoscaling from overwhelming a database?
225. 🔥 **How do you design autoscaling for unpredictable traffic spikes?**
