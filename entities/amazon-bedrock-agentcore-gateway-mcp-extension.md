---

title: "Extending MCP support for Amazon Bedrock AgentCore Gateway"
created: 2026-06-02
updated: 2026-12-06
type: entity
tags: [agent, aws, bedrock, mcp, agentcore, tool-schema]
sources: [raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway, raw/articles/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec]
confidence: 0.75
provenance_state: inferred
review_value: 8
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Extending MCP support for Amazon Bedrock AgentCore Gateway

## Unite MCP servers for enterprise through AgentCore Gateway

Without a centralized gateway, every MCP server that your organization builds must independently handle credentials, policy enforcement, private connectivity, and logging. This means that your legal team’s contract review MCP server, your finance team’s data retrieval MCP server, and your operations team’s incident response MCP server each carry the same infrastructure burden. Security teams review each server individually, developers wait for approvals, and nobody has a unified view of how MCP infrastructure is being used across the organization. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

[AgentCore Gateway](<https://aws.amazon.com/blogs/machine-learning/transform-your-mcp-architecture-unite-mcp-servers-through-agentcore-gateway/>) helps avoid this duplication by establishing a single-entry point that MCP traffic flows through. The following diagram shows the main features for AgentCore Gateway that allow central governance and control. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

Each team builds only the business logic for their MCP server. AgentCore Gateway handles everything else. It aggregates capabilities across different target types, including [MCP servers](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-MCPservers.html>), [REST APIs](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-schema-openapi.html>), [AWS Lambda](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-add-target-lambda.html>) functions, and [more](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-supported-targets.html>). [Resource-based policies (RBP)](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-based-policies.html>) control who can invoke AgentCore Gateway, for example, restricting invocation to an [Amazon Virtual Private Cloud (Amazon VPC)](<https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html>). [Service control policies (SCPs)](<https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html>) govern how AgentCore Gateway is maintained within your AWS organization. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

For network isolation, [AgentCore Gateway](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-interface-endpoints.html>) supports [AWS PrivateLink](<https://aws.amazon.com/privatelink/>) for both control plane and data plane operations so that traffic stays within your Amazon VPC boundaries. You can also connect to private API endpoints or MCP servers through [managed VPC resource mode](<https://aws.amazon.com/blogs/machine-learning/configuring-amazon-bedrock-agentcore-gateway-for-secure-access-to-private-resources/>). Centralized [application](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-gateway-metrics.html>) and [identity](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-identity-metrics.html>) logs help you manage audit and compliance requirements. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

With [interceptor](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-interceptors.html>) capability, AWS Lambda functions can customize requests and responses, enabling fine-grained access control, sanitization, custom authorization logic, and [more](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-interceptors-examples.html>). Integration with [AgentCore Policy (Preview)](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html>) provides agentic guardrails defined around your tools for deterministic policy enforcement at a centralized plane. AgentCore Gateway also helps facilitate the [OAuth 2.0 authorization code flow](<https://aws.amazon.com/blogs/machine-learning/connecting-mcp-servers-to-amazon-bedrock-agentcore-gateway-using-authorization-code-flow/>), where the agent authenticates on behalf of a user before invoking tools. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

Now, you will walk through the new capabilities that we’re adding to AgentCore Gateway to further strengthen enterprise MCP support. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

## Surface your MCP server primitives through a single gateway

AgentCore Gateway becomes a single MCP endpoint that aggregates capabilities from every MCP server in your organization. Clients see one unified tool catalog, one prompt library, and one resource namespace, not 20 separate connections to manage. Under the hood, AgentCore Gateway supports all three MCP primitives: tools, prompts, and resources. Tool definitions in MCP include an optional `outputSchema` for defining expected output structure and `annotations` describing behavioral properties such as whether a tool is read-only or destructive, alongside the standard `name`, `icons`, `description`, and `inputSchema`. The gateway also supports prompts, resources, and resource templates through their full set of MCP methods: `tools/list`, `tools/call`, `prompts/list`, `prompts/get`, `resources/list`, `resources/read`, and `resources/templates/list`. The following architecture diagram shows how AgentCore Gateway facilitates list and invoke calls. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

In the default listing mode, AgentCore Gateway discovers and caches tools, prompts, and resources from connected MCP server targets. This cache is implicitly refreshed whenever you call [CreateGatewayTarget](<https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreateGatewayTarget.html>) or [UpdateGatewayTarget](<https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_UpdateGatewayTarget.html>), and can be explicitly refreshed using the [SynchronizeGatewayTargets](<https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_SynchronizeGatewayTargets.html>) API. When clients make list calls such as `tools/list`, `prompts/list`, or `resources/list`, AgentCore Gateway returns the response directly from this cache without invoking the MCP server target. The actual interaction with the MCP server target only happens during invoke operations: `tools/call`, `prompts/get`, and `resources/read`. At that point AgentCore Gateway routes the request to the correct target. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

Tools and prompts returned by AgentCore Gateway are prefixed with the target name using the format `targetName___`. Unlike tools and prompts, resource URIs are returned without a target name prefix; the original URI from the downstream MCP server is passed through. When creating an MCP server target that exposes resources, you can optionally specify a `resourcePriority` value (1–1000) to control how AgentCore Gateway resolves conflicts when multiple targets expose the same resource URI. If no priority is defined, a default value of 1000 is applied. When a conflict occurs, AgentCore Gateway returns the resource from the target with the lowest `resourcePriority` value. If two conflicting resources share the same priority, the resource from the target that was synchronized first is returned. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

Because resource URIs are provided by the downstream MCP server target and aren’t validated or sanitized by AgentCore Gateway, take care with untrusted targets. A malicious or compromised MCP server could return URIs pointing to internal endpoints or local file system paths. Validate and sanitize resource URIs before following them, and don’t automatically fetch or render URIs from untrusted MCP server targets. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

## Dynamic listing for runtime flexibility

Some MCP servers personalize their capabilities per user. A permissions-aware server might expose `approve_expense` only to managers, or a multi-tenant server might surface HIPAA-compliant tools only for healthcare customers. Dynamic listing lets you preserve that server-side access control while still routing through AgentCore Gateway. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

When creating a target, you choose between two listing modes: _default_ and _dynamic_. In default listing mode, AgentCore Gateway invokes the MCP server during `CreateGatewayTarget` or `UpdateGatewayTarget` operations to discover and cache tools, prompts, and resources. This cache can be explicitly refreshed using the `SynchronizeGatewayTargets` API. When clients make list calls, AgentCore Gateway serves the response directly from this cache without contacting the backend server. In dynamic listing mode, AgentCore Gateway doesn’t invoke the MCP server during `CreateGatewayTarget` or `UpdateGatewayTarget` operations. Instead, list calls are forwarded live to the MCP server at request time, using the identity of the calling user. In both modes, invoke operations such as `tools/call`, `prompts/get`, and `resources/read` route directly to the MCP server target. The following architecture diagram illustrates how both modes work together. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

MCP Server 1 is configured with dynamic listing mode, while MCP Server 2 and 3 use default listing mode. The AgentCore Gateway cache contains only the capabilities from the default mode servers. During list calls, the response is paginated; the cached and MCP Server 1 primitives are returned on different pages. Because the primitives aren’t indexed at AgentCore Gateway for dynamic listing targets, the [semantic tool search](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-using-mcp-semantic-search.html>) capability can’t be used. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

This dual-mode architecture also gives you flexibility for multi-tenancy and fine-grained access control (FGAC). For both listing modes, you can enforce policies centrally using AgentCore Policy or AWS Lambda response interceptors to filter capabilities based on tenant identity. For example, you can restrict a tenant to only see read-only tools. For dynamic listing mode, you can manage access control directly at the MCP server itself, since list operations execute under the end user’s identity, and the MCP server target returns only the capabilities that user is authorized to access. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

## Streaming, session management, and elicitation

Many enterprise MCP workflows go beyond straightforward request-response tool calls. An MCP server might need to stream progress updates while generating a report, pause mid-execution to ask a user for approval before performing a sensitive action, or maintain context across a multi-step conversation that spans several tool invocations. AgentCore Gateway supports Streamable HTTP transport, MCP session management, and elicitation, which enable stateful, real-time, human-in-the-loop interactions. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

### Streamable HTTP

Without streaming, a tool call that takes 45 seconds returns nothing until completion, and the user stares at a spinner. With streaming, they see progress events in real time. When a client sends a `tools/call` request with `Accept: application/json, text/event-stream`, AgentCore Gateway opens an SSE stream and forwards events from the MCP server target in real time, including progress notifications, logging messages, and the final tool result. Clients that send only `Accept: application/json` continue to receive a single JSON response, preserving full backward compatibility. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

When response streaming is enabled on AgentCore Gateway, the response interceptor behavior changes and must check the `isStreamingResponse` field in `gatewayResponse` to distinguish between streaming and non-streaming responses. The response interceptor is invoked for events that contain a JSON-RPC `id` field. The response interceptor isn’t invoked for `notifications/progress`, `notifications/message`, and `pings`. To enable streaming, set the `enableResponseStreaming` block during the `CreateGateway` or `UpdateGateway` API call. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]


"protocolConfiguration": {^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

      "mcp": {
        "streamingConfiguration": {^[raw/articles/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec.md]

          "enableResponseStreaming": true^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

        }
      }
    } ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

When thinking about streaming use cases with AgentCore Gateway, keep the following in mind. AgentCore Gateway determines the HTTP status code from the first event in the stream. If an error occurs mid-stream, it’s delivered as a JSON-RPC error object within an SSE frame rather than as an HTTP status code, since the status has already been sent. Pre-stream errors such as authentication failures, throttling, or validation errors are returned as standard JSON-RPC error responses with no SSE framing. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

### Session management

Session management introduces stateful multi-turn workflows to AgentCore Gateway. When you enable sessions, AgentCore Gateway generates a `Mcp-Session-Id` on the first initialize request and returns it as a response header. The client includes this header on subsequent requests, allowing AgentCore Gateway to track client interactions, maintain mappings to downstream MCP server sessions, and correlate elicitation requests across tool calls. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

To enable sessions, add a `sessionConfiguration` block during the `CreateGateway` or `UpdateGateway` API call. You can configure the session timeout from a minimum of 15 minutes to a maximum of 8 hours. The default is 1 hour. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]


"protocolConfiguration": {^[raw/articles/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec.md]

      "mcp": {
        "sessionConfiguration": {^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

          "sessionTimeoutInSeconds": 3600

        }
      }
    } ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

Sessions are scoped to the authenticated user. AgentCore Gateway derives the user identity from the authorization context, the JWT bearer token for OAuth ingress or the IAM credentials for AWS_IAM ingress, and validates that every request within a session originates from the same user. This helps prevent session hijacking, where one client attempts to use another client’s session identifier. AgentCore Gateway returns HTTP 400 if a session-enabled gateway receives a request without an `Mcp-Session-Id` header, and HTTP 404 for expired or non-existent sessions. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

Behind the scenes, AgentCore Gateway persists the session ID in a fully managed durable store to manage sessions across requests. When AgentCore Gateway receives the first tool call for a given MCP server target within a session, it initializes a connection to that target, negotiates capabilities on behalf of the client, and stores the target session identifier. Subsequent tool calls to the same target within the session reuse this mapping, avoiding repeated initialization overhead. Because of this behavior, AgentCore Runtime doesn’t need to cold-start a new micro-VM on each request, resulting in faster response times. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

When thinking about sessions for your AgentCore Gateway, keep the following in mind. Enabling sessions is a prerequisite for elicitation. If you’re using header propagation to forward `Mcp-Session-Id` to targets today, you can’t simultaneously enable session management because the gateway needs to own the session lifecycle. If a downstream MCP server session expires before the gateway session timeout, the gateway re-initializes the target transparently and continues serving the client. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

### Elicitation

Elicitation enables MCP servers behind AgentCore Gateway to pause execution and request input from the end user. This is particularly valuable for high-risk operations where the server needs explicit user confirmation, structured data collection, or out-of-band authentication before proceeding. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

AgentCore Gateway supports the following elicitation modes. In _form mode_ , the MCP server sends a flat JSON Schema describing the fields that it needs, and the client renders a form for the user to complete. In _URL mode_ , the server sends a URL that the client opens for the user, typically an OAuth consent screen or an external approval workflow. In _URL exception mode_ , the server returns `URLElicitationRequiredError` containing a URL, prompting the client to redirect the user and retry the tool call after the user completes the external flow. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

Here’s how form mode elicitation works through AgentCore Gateway. Steps 1–6 cover session initialization and tool discovery. After that, the client sends a `tools/call` request with the `Mcp-Session-Id` header. AgentCore Gateway forwards the tool call to the MCP server target. The target opens an SSE stream and sends an `elicitation/create` request. AgentCore Gateway forwards the `elicitation/create` request to the client on the SSE stream. The client presents the form to the user and collects the response. The client then sends the elicitation response (action: accept or decline) using the same `Mcp-Session-Id`. AgentCore Gateway forwards the response to the MCP server target, which acknowledges HTTP 202 Accepted. The target continues to process the request with the new information. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

Elicitation requires both streaming and sessions to be enabled on your gateway. AgentCore Gateway respects capability negotiation; it only declares elicitation support to a downstream MCP server when the connecting client has declared support for it during initialization. This means if a client doesn’t support elicitation, the MCP server won’t attempt to send elicitation requests, avoiding unexpected behavior. AgentCore Gateway also supports multiple active elicitations per session, so a client can have concurrent tool calls each with their own pending elicitation. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

When thinking about elicitation for your AgentCore Gateway, keep the following in mind. Elicitation timeout is governed by the AgentCore Gateway connection timeout. If a user takes longer than the connection timeout to respond to a form or complete a URL flow, the request times out. Plan your connection timeout accordingly for workflows that involve human interaction. If the connection between the client and AgentCore Gateway breaks during an elicitation, AgentCore Gateway does not support resuming that specific tool call. The client should retry the original `tools/call` request. The gateway supports elicitation pass-through for MCP server targets only. For non-MCP target types such as REST APIs or AWS Lambda functions, elicitation is not applicable since those targets do not initiate elicitation requests. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

## OAuth 2.0 on-behalf-of token exchange

When your agents need to access downstream resources on behalf of authenticated users, AgentCore Gateway supports OAuth 2.0 on-behalf-of (OBO) token exchange through AgentCore Identity. This enables a zero-trust authentication model where the original user’s identity is preserved and propagated through every hop in the request chain, while each layer receives a token scoped precisely to its intended audience. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

The MCP client authenticates to AgentCore Gateway with JWT A, scoped to the gateway audience (`aud: gw`), over the `/mcp` streamable HTTP connection. When AgentCore Gateway needs to call a downstream MCP server target, it calls AgentCore Identity to exchange JWT A for JWT B, now scoped to the MCP server audience (`aud: mcp`). If the MCP server in turn needs to call a further downstream API, it can use `GetResourceOAuth2Token` to obtain JWT C scoped to the downstream API audience (`aud: api`). At every hop, the original user identity (`sub: X`) is carried forward, so downstream services can enforce fine-grained, per-user authorization without triggering additional consent flows. The claims used in this flow are strictly for example purposes, and should only be used to understand this diagram. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

AgentCore Identity acts as the central token broker for this entire flow. It provides a secure token vault for storing OAuth credentials and client secrets so that neither AgentCore Gateway nor MCP servers need to manage credentials directly, and workload identity for service-to-service authentication using AWS workload identity rather than long-lived secrets. It supports standard token exchange ([RFC 8693](<https://www.rfc-editor.org/rfc/rfc8693.html>)) or JWT authorization grant ([RFC 7523](<https://www.rfc-editor.org/rfc/rfc7523.html>)), depending on the identity provider. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

## Conclusion

With this release, you can build stateful multi-turn agent workflows with real-time progress streaming, human approval gates that pause and resume execution, and zero-trust identity propagation, through a single managed endpoint. No custom session stores, no hand-rolled streaming infrastructure, no shared service account credentials. Your MCP servers stay focused on business logic. AgentCore Gateway handles the rest: discovery, streaming, state, identity, and policy, centrally governed and incrementally adoptable. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

To get started, review the [Amazon Bedrock AgentCore Gateway documentation](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html>) for configuration details on each feature covered in this post. For hands-on examples, visit the [GitHub samples repository](<https://github.com/awslabs/agentcore-samples/tree/main/01-tutorials>). If you’re already running MCP servers behind AgentCore Gateway, you can adopt these capabilities incrementally without changes to your existing AgentCore Gateway or target configurations. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

* * *

## About the authors

### Anagh Agrawal

[Anagh](<https://www.linkedin.com/in/anaghagrawal96/>) is a Software Engineer with Amazon Bedrock AgentCore, where he builds core Gateway infrastructure powering agentic AI experiences. He has previously worked on Amazon Bedrock Agents and brings distributed systems and cryptographic services experience from his time at AWS Key Management Service. He holds an MS in Computer Science from Stony Brook University. Outside of work, Anagh is a musician who plays piano and ukulele, and an avid hiker with a love for anything outdoors. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

### Eashan Kaushik

[Eashan](<https://www.linkedin.com/in/eashan-kaushik/>) is a Specialist Solutions Architect AI/ML at Amazon Web Services. He focuses on building generative AI solutions while prioritizing a customer-centric approach to his work. Before this role, he obtained an MS in Computer Science from NYU Tandon School of Engineering. Outside of work, he enjoys sports, lifting, and running marathons. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

### Ke Ma

Ke is a Software Engineer with Amazon Bedrock AgentCore Gateway, a platform designed to provide a straightforward and secure way for developers to build, deploy, discover, and connect to multiple agentic AI capabilities at scale. Before this role, she obtained an MS in Computer Engineering from the University of California, Irvine. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

### Kyungna Kim

Kyungna is a Software Engineer on Amazon Bedrock AgentCore Gateway, where she builds infrastructure for developers to turn APIs and services into secure, discoverable tools for AI agents at scale. Before this role, she worked on Amazon Bedrock Agents, helping developers build autonomous agents to orchestrate foundation models. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

### Tejas Dastane

[Tejas](<https://www.linkedin.com/in/tejas-dastane>) is an experienced Software Engineer with Amazon Bedrock AgentCore Gateway, where he builds core infrastructure for creating MCP server gateways used by AI agents. Previously, he worked on the agentic infrastructure for Amazon Bedrock Agents, and also has experience working with robotics applications in the cloud and compute services such as AWS Batch. ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]


## 第 2 来源 — MCP 2026-07-28 规范更新

MCP 于 2026-07-28 发布了最大规模的协议修订，核心变化有三：协议无状态化、HTTP 标准化、扩展系统治理。AgentCore Gateway 第一时间通过 `UpdateGateway` API 支持新版协议。^[raw/articles/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec.md]

### MCP 无状态化

2026-07-28 之前，每个 Streamable HTTP 连接以 `initialize`/`initialized` 握手开始，服务器颁发 `Mcp-Session-Id`，后续请求必须携带。这要求负载均衡器启用粘性会话，或后端共享会话存储。新协议移除握手和会话后，远程 MCP 服务器成为标准 HTTPS 端点——请求可路由到任意服务器实例，无需会话亲和性。每次请求在 `_meta` 参数中携带协议版本、客户端信息和能力声明；新增 `server/discover` 方法使客户端随时了解服务器支持的能力。^[raw/articles/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec.md]

### HTTP 标准化

新协议在 HTTP 头部暴露操作意图：`Mcp-Method` 和 `Mcp-Name` 头部使中间件（负载均衡器、API 网关、限流器）无需解析 JSON-RPC body 即可路由、限流和计量。响应加入 `ttlMs` 和 `cacheScope` 缓存元数据（借 HTTP `Cache-Control` 语义），客户端可缓存 `tools/list` 响应指定时长而无需维持 SSE 连接。W3C Trace Context 键（`traceparent`、`tracestate`、`baggage`）正式化在 `_meta` 中，使分布式追踪可从 agent 传播到 MCP 客户端、网关、下游服务。^[raw/articles/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec.md]

### 扩展系统与授权升级

新版本引入 governed extensions framework（特性生命周期策略、conformance-suite 要求），保证协议演进的向后兼容性。授权方面与 OAuth 2.0 和 OpenID Connect 企业实践对齐。AgentCore Gateway 的响应拦截器会检查 `isStreamingResponse` 字段以区分流式/非流式响应，并强制头部绑定验证（输入 schema 标记为 header-bound 的字段，若头部缺失或与 body 矛盾返回 HTTP 400）。^[raw/articles/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec.md]

### 实践启示

MCP 2026-07-28 对 Agent 系统架构的影响：无状态化使 MCP 服务器层的水平扩展从"需要基础设施支持"变为"天然支持"；HTTP 标准化使标准基础设施（ALB/API Gateway/CloudFront）可直接处理 MCP 流量，无需专门中间件；缓存元数据降低了 MCP 服务器的发现请求负载。AgentCore Gateway 一直是 MCP 协议的抽象层，新版协议使这一抽象更薄、更透明——gateway 的角色从"协议翻译"向"协议路由+策略执行"演进。^[raw/articles/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec.md]

## 深度分析

### 1. 列表模式的双轨治理:缓存应答与按身份实时转发
AgentCore Gateway 把「目录从哪里来」从固定实现变成一对治理选项。默认列表(default)模式下,网关在 CreateGatewayTarget / UpdateGatewayTarget 时调用后端 MCP server 完成发现并写入缓存,SynchronizeGatewayTargets 提供显式刷新;此后 tools/list、prompts/list、resources/list 一律由缓存直接应答,真正落到后端的只有 tools/call、prompts/get、resources/read 三类 invoke 操作。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:34]动态列表(dynamic)模式则把发现推迟到请求时:list 调用带着终端用户的身份实时转发,让权限感知的服务器——只向经理暴露 approve_expense、只向医疗客户暴露 HIPAA 合规工具——保留服务端访问控制,同时仍经由统一网关入口。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:42-44]这一分工有明确代价:动态目标的能力不进网关索引,list 响应被分页拆散,语义工具搜索(semantic tool search)也因此不可用。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:46]因此这是治理架构决策而非功能开关:集中缓存换取统一视图与集中式 FGAC(经 AgentCore Policy 或 Lambda 响应拦截器按租户身份过滤能力,例如把租户限制在只读工具),实时转发换取服务端自主的个性化目录。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:48]

### 2. 有状态能力栈的三层依赖:流式 → 会话 → 人工介入
流式、会话、人工介入不是平级的功能清单,而是一条依赖链:流式是会话的传输层前提,会话是人工介入(elicitation)的注册前提。流式侧,客户端发送 Accept: text/event-stream 时网关打开 SSE 流,实时转发进度通知、日志消息与最终结果;只发 Accept: application/json 的旧客户端继续收到单一 JSON 响应,完全向后兼容。启用 enableResponseStreaming 后响应拦截器行为改变:必须用 gatewayResponse 的 isStreamingResponse 字段区分两种响应,且拦截器不再被 notifications/progress、notifications/message 与 ping 事件触发。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:56-58]HTTP 状态码由流中第一个事件决定,中途错误只能以 SSE 帧内的 JSON-RPC 错误对象送达;认证失败、限流这类流前错误仍是标准 JSON-RPC 错误响应。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:69]会话侧,首个 initialize 请求签发 Mcp-Session-Id 响应头,超时可在 15 分钟到 8 小时之间配置(默认 1 小时);会话绑定到从授权上下文推导的用户身份——OAuth 入口取 JWT、AWS_IAM 入口取 IAM 凭证——同一会话内所有请求必须同源,缺失会话头的请求返回 HTTP 400,过期或不存在的会话返回 HTTP 404。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:73-75] ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:86]实现上,会话 ID 持久化在托管存储;同一会话内首次调用某目标时才建立连接、代客户端协商能力并保存目标侧会话标识,后续调用复用该映射,避免重复初始化开销。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:88]elicitation 在此之上提供 form、URL、URL 异常三种模式,并以能力协商收口:只有客户端在初始化时声明支持,网关才向下游声明支持,单会话还允许多人介入请求并发挂起。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:96] ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:100]运维约束同样具体:人工介入超时受网关连接超时约束;连接中断后不支持续接该次工具调用,只能重试原始 tools/call;pass-through 仅对 MCP 目标生效。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:102]

### 3. OAuth 2.0 OBO 三跳令牌交换:零信任链的令牌经济学
委托认证的关键设计是「逐跳收窄受众、全程保留用户」。MCP 客户端以 aud: gw 的 JWT A 认证到网关;网关调用下游 MCP server 时,经 AgentCore Identity 把 JWT A 换成 aud: mcp 的 JWT B;后者再访问更下游 API 时,用 GetResourceOAuth2Token 取 aud: api 的 JWT C。每一跳都携带原始用户身份(sub: X),下游服务可做逐用户细粒度授权而不触发新的同意流。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:106-108]AgentCore Identity 是整条链的中央令牌代理:OAuth 凭证与客户端密钥存入安全令牌库,网关与 MCP server 都不直接持有;服务间认证用 AWS 工作负载身份替代长期密钥;协议上同时支持标准令牌交换 RFC 8693 与 JWT 授权许可 RFC 7523。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:110]这与 [[entities/aws-bedrock-agentcore-identity-security|AgentCore Identity 安全机制]]描述的身份平面互为表里:网关把「谁能调用工具」的策略判定与「以谁的身份调用」的凭证判定分离到两个中心化平面。

### 4. 安全边界的两面性:治理收口与未校验资源 URI 的新攻击面
中心化既是护栏也是放大器。收口侧,资源型策略(RBP)控制谁能调用网关(例如限制在 VPC 内),服务控制策略(SCP)约束网关在组织内的维护方式,PrivateLink 让控制面与数据面流量都留在 VPC 边界内,集中化应用与身份日志承载审计合规;Lambda 拦截器承载细粒度访问控制、清洗与自定义授权,AgentCore Policy(Preview)则在中心平面提供围绕工具的确定性策略强制。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:22-26]但同一份原文明确警告了反向攻击面:tools 与 prompts 以 targetName___ 前缀隔离命名空间,资源 URI 却不带前缀、由下游目标原样透传,网关既不校验也不清洗——被攻陷的 MCP server 可以返回指向内网端点或本地文件路径的 URI;调用方必须在跟进之前自行校验与清洗,且不得自动抓取或渲染不可信目标的 URI。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:36] ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:38]这正是企业 MCP 安全讨论(参见 [[entities/ai-gateways-vs-mcp-gateways-what-security-teams-need-to-know|AI 网关与 MCP 网关安全对比]])把「网关内能力一致性」列为一级风险的原因:前缀约定覆盖工具与提示词、独独漏掉资源,是协议集成层最典型的缝隙。

### 5. 生态位:从工具目录到企业 MCP 总线,与 2026-07-28 规范的衔接
把六项新能力放回实体正文第二来源(MCP 2026-07-28 规范更新,细节来自该独立来源)的脉络,网关的演进方向清晰:工具、提示词、资源三类原语全部成为一等公民,经完整方法集(tools/list、prompts/get、resources/read、resources/templates/list 等)在统一端点暴露;流式、会话、elicitation 补齐无状态 RPC 之上的有状态交互层;令牌交换补齐跨系统信任层——一条可增量采纳的企业 MCP 总线形态成形。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:32]原文结论把定位说得直白:无自定义会话存储、无手搓流式基础设施、无共享服务账号凭证,MCP server 专注业务逻辑,发现、流式、状态、身份与策略由网关集中治理。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:114]已把 MCP server 跑在网关之后的企业,不改既有 Gateway 与目标配置即可增量采纳这些能力。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md:116]在 wiki 语境中,它与 [[concepts/model-context-protocol-mcp|MCP 协议概念页]]、规范侧的 [[entities/mcp-2026-07-28-stateless-extensions-ema|MCP 2026-07-28 无状态扩展]]与 [[entities/extending-mcp-support-for-amazon-bedrock-agentcore-gateway|同源实体]]构成「协议演进 → 网关承载」的完整链路;对 [[entities/agentcore-harness|AgentCore Harness]] 这类执行框架,这些能力意味着工具调用循环可把重试、审批与身份传递下沉到基础设施层。

## 实践启示

### 1. Agent >5 个时：引入工具网关
当 agent 数量超过 5 个时，直接管理工具调用变得混乱——引入 AgentCore Gateway 或类似工具网关统一管理。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

### 2. 用 MCP 协议降低工具集成成本
MCP 使工具一次集成、多 agent 复用——不要为每个 agent 单独集成工具，而是通过 MCP 标准化接口。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

### 3. Gateway 层实施安全策略
在 Gateway 层集中实施认证、授权、审计——比在每个工具端点分别实施更可靠、更易维护。^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]


### 4. 评估 AWS 锁定风险
如果未来可能多云部署，评估 Gateway 的可替换性——或使用开源 MCP gateway（如 mcp-proxy）作为中间层。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

### 5. 监控 Gateway 的延迟和可用性
Gateway 是 agent 工具调用的单点——监控其延迟、错误率和可用性，确保不影响 agent 性能。 ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]

## 相关实体
- [[entities/building-a-secure-auth-code-flow-setup-using-agentcore-gatew]]
- [[entities/mcp-serveramazon-bedrock-agentcorequick-suite]]
- [[entities/building-ai-agents-for-business-support-using-amazon-bedrock]]
- [[entities/amazon-quick-bedrock-agentcore-finops-chat]]
- [[entities/introducing-os-level-actions-in-amazon-bedrock-agentcore-browser]]
- [[moc/tool-use-mcp-patterns|MOC]]

→ [[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway|原文存档（Gateway 基本功能）]]
→ [[raw/articles/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec|原文存档（MCP 2026-07-28 规范更新）]] ^[raw/articles/extending-mcp-support-for-amazon-bedrock-agentcore-gateway.md]