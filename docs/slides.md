---
marp: true
theme: default
paginate: true
header: "Streaming AI Responses with Flet"
footer: "Tutorial 2: Async & Streaming"
---

# Streaming AI Responses

## Converting to Async and Adding Streaming

### Preparing for Production Concepts

---

## What is Streaming?

### Traditional Approach (Blocking)

```text
User sends message
    ↓
Wait... (5-10 seconds)
    ↓
Complete response appears
```

### Streaming Approach (Real-time)

```text
User sends message
    ↓
Tokens appear one by one
    ↓
Response builds in real-time
```

---

## Why Stream?

### User Experience Benefits

- **Perceived Performance**: Users see progress immediately
- **Feels Faster**: First token arrives in ~0.5s vs 5-10s wait
- **More Engaging**: Watching text appear is interactive
- **Better Feedback**: Users know the system is working

### Technical Benefits

- **Non-blocking**: UI stays responsive during generation
- **Memory Efficient**: Process tokens as they arrive
- **Scalable**: Can handle long responses without blocking

---

## The Key Change: Async/Await

### Before (Synchronous)

```python
def send_query(e):
    response = requests.post(url, json=data)
    result = response.json()
    display(result)
```

**Problem**: Blocks the entire UI while waiting

---

## Converting to Synchronous

### After (Asynchronous)

```python
async def send_query(e):
    async with httpx.AsyncClient() as client:
        async with client.stream("POST", url, json=data) as response:
            async for line in response.aiter_lines():
                update_ui(line)
```

**Solution**: UI stays responsive, updates as data arrives

---

## Understanding Async/Await

### What is `async def`?

- Marks a function as **asynchronous**
- Can use `await` to pause execution
- Returns a coroutine (not executed immediately)

### What is `await`?

- Pauses function execution
- Waits for async operation to complete
- Allows other code to run in the meantime

---

## Example Async/Await Flow

```python
async def fetch_data():
    print("Starting...")
    await asyncio.sleep(1)  # Pause here, other code can run
    print("Done!")
```

---

## HTTP Libraries: requests vs httpx

### `requests` (Synchronous)

```python
import requests

response = requests.post(url, json=data)
result = response.json()  # Blocks until complete
```

- Simple, but **blocks** execution
- Can't stream easily
- Not suitable for async code

---

## `httpx` (Asynchronous)

```python
import httpx

async with httpx.AsyncClient() as client:
    async with client.stream("POST", url, json=data) as response:
        async for line in response.aiter_lines():
            process(line)  # Process as it arrives
```

- **Non-blocking** async operations
- Built-in streaming support
- Perfect for real-time updates

---

## How Streaming Works

### The Request

```python
json={
    "model": "llama3.2:latest",
    "prompt": user_query,
    "stream": True,  # ← Key: Enable streaming!
}
```

---

## The Response Stream

```text
Server sends JSON lines, one per token:
{"response": "Hello", "done": false}
{"response": " there", "done": false}
{"response": "!", "done": false}
{"response": "", "done": true}  ← Signals completion
```

---

## Processing the Stream

### Step 1: Create Streaming Connection

```python
async with httpx.AsyncClient(timeout=30.0) as client:
    async with client.stream("POST", url, json=data) as response:
```

---

### Step 2: Read Lines Asynchronously

```python
async for line in response.aiter_lines():
    if line:
        chunk = json.loads(line)
```

---

### Step 3: Extract and Accumulate Tokens

```python
if "response" in chunk:
    token = chunk["response"]
    accumulated_text += token
```

---

## Updating the UI in Real-Time

### Create Streaming Control

```python
streaming_text_control = ft.Text("cory: ", size=14)
message_column.controls.append(streaming_text_control)
page.update()
```

---

### Update as Tokens Arrive

```python
async for line in response.aiter_lines():
    chunk = json.loads(line)
    token = chunk["response"]
    accumulated_text += token

    # Update UI immediately
    streaming_text_control.value = f"cory: {accumulated_text}"
    page.update()  # Refresh the display
```

**Result**: Text appears token by token!

---

## Starting the Stream

### Using `asyncio.create_task()`

```python
async def send_query(e):
    # ... prepare UI ...

    # Start streaming (non-blocking)
    asyncio.create_task(stream_response(user_query))
```

---

### Why `create_task()`?

- Starts the async function **without waiting**
- Returns control immediately
- Stream runs in background
- UI stays responsive

### Alternative (Don't Use)

```python
await stream_response(user_query)  # Blocks until complete!
```

---

## The Complete Flow

```text
1. User clicks "Send"
   ↓
2. send_query() runs
   - Adds user message to UI
   - Disables input/button
   - Starts stream_response() task
   ↓
3. stream_response() runs in background
   - Creates streaming text control
   - Opens HTTP stream connection
   - Processes tokens as they arrive
   - Updates UI for each token
   ↓
4. Stream completes
   - Saves final message
   - Re-enables controls
```

---

## Key Code Patterns

### Pattern 1: Async Function Definition

```python
async def stream_response(user_query: str):
    # Can use await here
```

---

### Pattern 2: Async Context Manager

```python
async with httpx.AsyncClient() as client:
    # Client automatically cleaned up
```

---

### Pattern 3: Async Iteration

```python
async for line in response.aiter_lines():
    # Process each line as it arrives
```

---

### Pattern 4: Non-blocking Task

```python
asyncio.create_task(stream_response(query))
# Continues immediately, doesn't wait
```

---

## Error Handling

### Try/Except for Stream Errors

```python
async def stream_response(user_query: str):
    try:
        # ... streaming code ...
    except httpx.RequestError as e:
        # Handle connection errors
        print(f"Error: {e}")
        # Clean up UI
        remove_streaming_control()
        re_enable_controls()
```

---

### Always Clean Up

- Remove failed streaming controls
- Re-enable disabled buttons/inputs
- Update message list appropriately

---

## State Management

### Streaming Control Reference

```python
streaming_text_control = None  # Global reference

async def stream_response(user_query: str):
    nonlocal streaming_text_control  # Access outer variable

    streaming_text_control = ft.Text("cory: ", size=14)
    # ... use it ...

    streaming_text_control = None  # Clear when done
```

---

### Why `nonlocal`?

- Allows modifying outer function's variable
- Needed to update the control reference
- Enables cleanup on error

---

## Performance Comparison

### Synchronous (Before)

```text
Time to first token: 5-10 seconds
Total response time: 5-10 seconds
User experience: Waiting with no feedback
```

---

### Streaming (After)

```text
Time to first token: ~0.5 seconds
Total response time: 5-10 seconds
User experience: Immediate feedback, engaging
```

**Same total time, but feels much faster!**

---

## Key Takeaways

1. **Streaming** = Data arrives incrementally, not all at once
2. **Async/Await** = Non-blocking code execution
3. **httpx** = Async HTTP library with streaming support
4. **`stream: True`** = Tells API to send tokens incrementally
5. **`async for`** = Process data as it arrives
6. **`create_task()`** = Start async function without blocking
7. **Real-time UI updates** = Better user experience

---

## Common Pitfalls

### ❌ Forgetting `async def`

```python
def stream_response():  # Won't work!
    async with httpx.AsyncClient():  # Error!
```

---

### ❌ Using `await` with `create_task()`

```python
await asyncio.create_task(...)  # Defeats the purpose!
```

### ❌ Blocking the stream

```python
await stream_response()  # Blocks UI!
```

---

### ✅ Correct Pattern

```python
async def stream_response():
    # ... async code ...

asyncio.create_task(stream_response())  # Non-blocking
```

---

## Next Steps

---

## Applying Patterns to Other Systems

### The Same Concepts Work Everywhere

- **Async/Await**: Universal pattern for non-blocking code
- **Streaming**: Works with any HTTP-based system
- **Real-time Updates**: Can be applied to web, mobile, desktop

**Key**: Understand the patterns, adapt to your framework

---

## Key Patterns Across Systems

### Universal Pattern 1: Async Function Definition

Flet, FastAPI, Django, Mobile: All use `async def`

```python
async def stream_response():
    # Works everywhere
```

---

### Universal Pattern 2: Async HTTP Client

httpx works with any async framework

```python
async with httpx.AsyncClient() as client:
    async with client.stream(...) as response:
        async for line in response.aiter_lines():
            # Process stream
```

---

### Universal Pattern 3: Streaming Response

Framework-specific, same concept

- **FastAPI**: `StreamingResponse`
- **Django**: `StreamingHttpResponse`
- **Flet**: `page.update()` in loop
- **WebSockets**: `await websocket.send()`

---

## FastAPI: Server-Side Streaming

### Streaming Response Endpoint

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
import httpx
import json

app = FastAPI()
```

---

```python
@app.post("/chat/stream")
async def stream_chat(prompt: str):
    async def generate():
        async with httpx.AsyncClient() as client:
            async with client.stream(
                "POST",
                "http://ollama:11434/api/generate",
                json={"model": "llama3.2", "prompt": prompt, "stream": True}
            ) as response:
                async for line in response.aiter_lines():
                    if line:
                        yield f"data: {line}\n\n"

    return StreamingResponse(generate(), media_type="text/event-stream")
```

---

## FastAPI: Client-Side Consumption

---

### JavaScript EventSource

```javascript
const eventSource = new EventSource("/chat/stream?prompt=Hello");

eventSource.onmessage = (event) => {
  const chunk = JSON.parse(event.data);
  if (chunk.response) {
    document.getElementById("response").textContent += chunk.response;
  }
  if (chunk.done) {
    eventSource.close();
  }
};
```

**Same async pattern, different transport!**

---

## Jinja2 Templates: Server-Sent Events

### Template with Streaming Support

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Streaming Chat</title>
  </head>
  <body>
    <div id="messages"></div>
    <form id="chat-form">
      <input type="text" id="prompt" />
      <button type="submit">Send</button>
    </form>
  </body>
</html>
```

---

```html

    <script>
      document.getElementById("chat-form").onsubmit = async (e) => {
        e.preventDefault();
        const prompt = document.getElementById("prompt").value;
        const eventSource = new EventSource(`/stream?prompt=${prompt}`);

        eventSource.onmessage = (event) => {
          const data = JSON.parse(event.data);
          document.getElementById("messages").innerHTML += data.response;
        };
      };
    </script>
  </body>
</html>
```

---

## HTMX: Declarative Streaming

### Using HTMX with SSE

```html
<div hx-ext="sse" sse-connect="/chat/stream" sse-swap="message">
  <div id="response"></div>
</div>

<form hx-post="/chat/stream" hx-target="#response">
  <input name="prompt" />
  <button>Send</button>
</form>
```

---

### FastAPI Endpoint

```python
@app.post("/chat/stream")
async def stream_chat(prompt: str):
    async def generate():
        # ... streaming logic ...
        yield f"data: {json.dumps({'response': token})}\n\n"

    return StreamingResponse(generate(), media_type="text/event-stream")
```

**HTMX handles the EventSource connection automatically!**

---

## React: Using Fetch with Streams

### React Component with Streaming

```javascript
function ChatComponent() {
  const [response, setResponse] = useState("");

  const sendMessage = async (prompt) => {
    const response = await fetch("/chat/stream", {
      method: "POST",
      body: JSON.stringify({ prompt }),
      headers: { "Content-Type": "application/json" },
    });

    const reader = response.body.getReader();
    const decoder = new TextDecoder();
```

---

```javascript
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;

      const chunk = decoder.decode(value);
      const lines = chunk.split("\n");

      for (const line of lines) {
        if (line.startsWith("data: ")) {
          const data = JSON.parse(line.slice(6));
          setResponse((prev) => prev + data.response);
        }
      }
    }
  };

  return <div>{response}</div>;
}
```

---

## Vue.js: Composition API - Component with Streaming

```javascript
import { ref } from "vue";

export default {
  setup() {
    const response = ref("");

    const streamResponse = async (prompt) => {
      const res = await fetch("/chat/stream", {
        method: "POST",
        body: JSON.stringify({ prompt }),
      });

      const reader = res.body.getReader();
      const decoder = new TextDecoder();
```

---

```javascript
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        const chunk = decoder.decode(value);
        const data = JSON.parse(chunk);
        response.value += data.response;
      }
    };

    return { response, streamResponse };
  },
};
```

---

## WebSockets: Bidirectional Streaming -FastAPI WebSocket Endpoint

```python
from fastapi import WebSocket

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()

    while True:
        prompt = await websocket.receive_text()

```

---

```javascript
        async with httpx.AsyncClient() as client:
            async with client.stream(
                "POST",
                "http://ollama:11434/api/generate",
                json={"model": "llama3.2", "prompt": prompt, "stream": True}
            ) as response:
                async for line in response.aiter_lines():
                    if line:
                        chunk = json.loads(line)
                        await websocket.send_text(chunk.get("response", ""))
```

---

## WebSocket Client (JavaScript) - Connecting and Streaming

```javascript
const ws = new WebSocket("ws://localhost:8000/ws");

ws.onopen = () => {
  ws.send("Hello, AI!");
};

ws.onmessage = (event) => {
  document.getElementById("response").textContent += event.data;
};

ws.onerror = (error) => {
  console.error("WebSocket error:", error);
};
```

**WebSockets**: Full-duplex, persistent connection

---

## Django: Streaming with Channels - Consumer

```python
from channels.generic.websocket import AsyncWebsocketConsumer
import httpx
import json

class ChatConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        await self.accept()

```

---

```python
    async def receive(self, text_data):
        async with httpx.AsyncClient() as client:
            async with client.stream(
                "POST",
                "http://ollama:11434/api/generate",
                json={"model": "llama3.2", "prompt": text_data, "stream": True}
            ) as response:
                async for line in response.aiter_lines():
                    if line:
                        chunk = json.loads(line)
                        await self.send(text_data=chunk.get("response", ""))
```

---

## Mobile Apps: Flutter/Dart - Streaming Example

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

Future<void> streamResponse(String prompt) async {
  final request = http.Request(
    'POST',
    Uri.parse('http://api.example.com/chat/stream'),
  );
  request.body = jsonEncode({'prompt': prompt});

```

---

```dart
  final streamedResponse = await request.send();

  await for (final chunk in streamedResponse.stream
      .transform(utf8.decoder)
      .transform(const LineSplitter())) {
    if (chunk.startsWith('data: ')) {
      final data = jsonDecode(chunk.substring(6));
      setState(() {
        responseText += data['response'];
      });
    }
  }
}
```

---

## Mobile Apps: React Native with Fetch Stream

```javascript
const streamResponse = async (prompt) => {
  const response = await fetch("http://api.example.com/chat/stream", {
    method: "POST",
    body: JSON.stringify({ prompt }),
    headers: { "Content-Type": "application/json" },
  });

  const reader = response.body.getReader();
  const decoder = new TextDecoder();

```

---

```javascript

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    const chunk = decoder.decode(value);
    const data = JSON.parse(chunk);

    setResponseText((prev) => prev + data.response);
  }
};
```

**Same patterns work across platforms!**

---

## Transport Layer Comparison

### Server-Sent Events (SSE)

```text
Pros:
- Simple, HTTP-based
- Automatic reconnection
- One-way (server → client)

Cons:
- One-way only
- Text-only format
```

---

### WebSockets

```text
Pros:
- Full-duplex (bidirectional)
- Binary support
- Lower latency

Cons:
- More complex setup
- Requires persistent connection
```

---

### HTTP Streaming

```text
Pros:
- Works with any HTTP client
- No special protocol
- Firewall-friendly

Cons:
- One-way only
- No automatic reconnection
```

---

## Choosing the Right Approach

### When to Use SSE

- Server needs to push updates
- Simple one-way streaming
- Want automatic reconnection
- Example: Live chat, notifications

---

### When to Use WebSockets

- Need bidirectional communication
- Real-time gaming, collaboration
- Lower latency requirements
- Example: Multiplayer apps, live editing

---

### When to Use HTTP Streaming

- Simple request/response streaming
- Working with existing HTTP infrastructure
- Mobile apps with fetch API
- Example: AI chat, file downloads

---

## Framework-Specific Notes

### FastAPI

- Built-in `StreamingResponse`
- Native async support
- Easy SSE implementation
- Great for modern Python web apps

---

### Django

- Use Channels for WebSockets
- `StreamingHttpResponse` for HTTP streaming
- Requires ASGI for async
- Good for existing Django projects

---

### Flask

- Use Flask-SSE extension
- Or implement manually with generators
- Can use async views (Flask 2.0+)
- Simpler setup than Django

---

## Summary: Universal Patterns

1. **Async/Await**: Works in Python, JavaScript, Dart, etc.
2. **Streaming**: Same concept across all frameworks
3. **Non-blocking**: Key to responsive applications
4. **Real-time Updates**: Better UX everywhere

**The patterns you learned apply universally!**

---

## Next Steps: Practice

1. Try FastAPI with SSE
2. Build a React component with streaming
3. Experiment with HTMX
4. Create a WebSocket version
5. Adapt to your preferred framework

**The concepts are the same, just different syntax!**
