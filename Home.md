# ai-agent

## Overview

`ai-agent` is the **unified LLM gateway service** within the `ai_backend_project` ecosystem. It abstracts all LLM platform differences behind a single interface, allowing every other service in the ecosystem to call any supported AI model without knowing the underlying API details.

---

## Position in the ai_backend_project Ecosystem

```
ai_backend_project/
├── ai-agent            ← YOU ARE HERE: LLM gateway, the only service that talks to AI platforms
├── ai-knowledge        ← Knowledge base service: RAG, document parsing, vector search
├── ai-analysis         ← Data analysis service: report generation, data insight
└── (other services)    ← Any service that needs LLM capability calls ai-agent via Dubbo
```

**Design principle**: No other service in the ecosystem is allowed to call LLM platforms directly. All AI model interactions are routed through `ai-agent`. This ensures centralized credential management, unified retry/rate-limit handling, and a single place to add new models.

---

## Module Structure

```
ai-agent/
├── ai-agent-client         # Public SDK: Dubbo interface definitions + DTOs
├── ai-agent-infrastructure # Infrastructure: OkHttp, Nacos config, retry
├── ai-agent-application    # Core logic: platform adapters (*ServiceImpl), domain models
└── ai-agent-starter        # Spring Boot entry: HTTP Controllers, Dubbo Provider impl
```

| Module | Responsibility |
|--------|---------------|
| `ai-agent-client` | Defines `LlmFacade` Dubbo interface and all shared DTOs. Consumer services only need this dependency. |
| `ai-agent-infrastructure` | OkHttp client management, Nacos configuration reading, JWT utilities, retry strategies. |
| `ai-agent-application` | Platform-specific adapters, domain models (`LlmRequest`, `LlmResponse`), platform router. |
| `ai-agent-starter` | Spring Boot bootstrap, HTTP REST Controllers (SSE streaming), Dubbo Provider implementation. |

---

## Tech Stack

| Category | Technology | Version |
|----------|-----------|---------|
| Language | Java | 17 |
| Framework | Spring Boot | 3.3.6 |
| Microservices | Spring Cloud / Spring Cloud Alibaba | 2023.0.3 / 2023.0.1.2 |
| RPC | Apache Dubbo (Triple protocol) | 3.3.4 |
| Service Registry & Config | Nacos | — |
| Secret Management | HashiCorp Vault | — |
| ORM | MyBatis-Plus | 3.5.9 |
| Database | MySQL | — |
| HTTP Client | OkHttp | — |
| JSON | Jackson | — |
| Utilities | Lombok, Commons-Lang3, java-jwt | — |
| Build | Maven (multi-module) | — |

---

## Supported LLM Platforms

| Platform | Format | Capabilities |
|----------|--------|-------------|
| Doubao (Volcengine) | OpenAI-compatible | Chat, Streaming, Multimodal, Function Calling |
| DeepSeek | OpenAI-compatible | Chat, Streaming (+ reasoning_content), Function Calling |
| OpenAI | OpenAI native | Chat, Streaming, Function Calling |
| Anthropic (Claude) | Anthropic native | Chat, Streaming, Function Calling |
| Qwen (Alibaba) | OpenAI-compatible | Chat, Streaming, Function Calling |
| Zhipu GLM | OpenAI-compatible | Chat, Streaming, Function Calling |
| Moonshot (Kimi) | OpenAI-compatible | Chat, Streaming, Function Calling |
| MiMo | OpenAI-compatible | Chat, Streaming, Function Calling |
| Gemini | OpenAI-compatible layer | Chat, Streaming, Function Calling |
| Minimax | OpenAI-compatible | Chat, Streaming, Function Calling |
| TokenHub | OpenAI-compatible | Chat, Streaming, Function Calling |
| Qianfan (Baidu) | OpenAI-compatible | Chat, Streaming, Function Calling |
| Ollama (local) | OpenAI-compatible | Chat, Streaming, Function Calling, Model List |

---

## How to Call ai-agent

### Option 1 — HTTP REST (for frontend / gateway)

```
POST /api/{platform}/chat           Synchronous chat
POST /api/{platform}/chat/stream    Streaming chat (SSE, text only)
POST /api/llm/chat                  Unified entry, routes by platform field
```

### Option 2 — Dubbo Triple RPC (for internal services like ai-knowledge, ai-analysis)

Add the client dependency:

```xml
<dependency>
    <groupId>com.ai.agent</groupId>
    <artifactId>ai-agent-client</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

**Synchronous call:**

```java
@DubboReference
private LlmFacade llmFacade;

LlmFacadeRequest req = new LlmFacadeRequest();
req.setPlatform("doubao");
req.setModelCode("doubao-pro-32k");
req.setMessages(List.of(LlmFacadeMessage.user("Hello")));

LlmFacadeResponse resp = llmFacade.chat(req);
System.out.println(resp.getContent());
```

**Streaming call:**

```java
llmFacade.chatStream(req, new StreamObserver<String>() {
    public void onNext(String chunk) {
        if (chunk.startsWith("[TOOL_CALLS]")) {
            // Server-aggregated tool call result, parse the JSON after the prefix
            String json = chunk.substring("[TOOL_CALLS]".length());
        } else {
            System.out.print(chunk); // text delta, render to user
        }
    }
    public void onError(Throwable t) { log.error("stream error", t); }
    public void onCompleted()        { System.out.println("\n[done]"); }
});
```

**Multimodal call:**

```java
LlmFacadeMessage msg = new LlmFacadeMessage();
msg.setRole("user");
msg.setContents(List.of(
    new LlmFacadeContent("text",  "What is in this image?", null),
    new LlmFacadeContent("image", "https://example.com/img.png", "auto")
));
LlmFacadeResponse resp = llmFacade.multimodalChat(req);
```

---

## Function Calling

Both the synchronous chat interface and the Dubbo streaming interface support Function Calling.

**Request fields:**

```json
{
  "platform": "doubao",
  "modelCode": "doubao-pro-32k",
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get current weather",
        "parameters": {
          "type": "object",
          "properties": { "city": { "type": "string" } },
          "required": ["city"]
        }
      }
    }
  ],
  "toolChoice": "auto",
  "messages": [{ "role": "user", "content": "Weather in Beijing?" }]
}
```

**Synchronous response** — the model requests a tool call:

```json
{
  "finishReason": "tool_calls",
  "toolCalls": [
    { "id": "call_abc", "name": "get_weather", "arguments": "{\"city\":\"Beijing\"}" }
  ]
}
```

**Multi-turn: feeding the tool result back:**

```java
messages.add(LlmFacadeMessage.ofToolCalls("call_abc", "get_weather", "{\"city\":\"Beijing\"}"));
messages.add(LlmFacadeMessage.ofToolResult("call_abc", "{\"temp\":\"25°C\",\"condition\":\"Sunny\"}"));
messages.add(LlmFacadeMessage.user("What about tomorrow?"));
```

**Streaming Function Calling** — server-side aggregation:

During streaming, `arguments` arrive as fragments. `ai-agent` aggregates them internally and emits a single `[TOOL_CALLS][...]` chunk at the end of the stream. Text chunks are pushed in real time as usual. The consumer only needs to check `chunk.startsWith("[TOOL_CALLS]")`.

---

## Request Flow

```
Consumer Service (ai-knowledge, ai-analysis, ...)
        │  @DubboReference
        ▼
LlmFacadeImpl  ──  DTO → Domain model conversion
        │
        ▼
LlmRouter  ──  resolves platform → ServiceImpl
        │
        ▼
*ServiceImpl  ──  builds request body, calls OkHttp
        │
        ▼
LLM Platform API  (Doubao / DeepSeek / OpenAI / ...)
```

---

## Configuration

Platform credentials (`apiKey`, `endpoint`, `modelCode`) are managed in **Nacos**. Data ID convention:

```
ai-agent-{platform}.json
```

Examples: `ai-agent-doubao.json`, `ai-agent-deepseek.json`, `ai-agent-openai.json`

Values in the request body always take precedence over Nacos defaults, so callers can override credentials per request.

---

## Local Development

```bash
# Compile all modules
mvn compile

# Package (dev profile is active by default)
mvn package

# Package for a specific environment
mvn package -P prod   # or -P test / -P stag

# Compile specific modules only
mvn compile -pl ai-agent-application,ai-agent-starter -am
```

**Prerequisites:** A running **Nacos** instance (default port `8848`) is required for the application to start, as it reads all platform credentials from Nacos on startup.

