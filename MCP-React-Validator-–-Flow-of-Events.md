

# MCP React Validator – Flow of Events

### 1. The user types a prompt in VS Code

You write something like:

> “Validate this component using the MCP React Validator.”

This happens inside GitHub Copilot Chat (in Ask mode or Agent mode).

---

### 2. Copilot parses the intent

Copilot’s language model analyzes the prompt and infers what you want:

* You are asking to validate a React component.
* It recognizes the phrase “React Validator,” which matches a known MCP tool.
* It finds a declared capability called “validate.”

From that reasoning, Copilot decides it should call the `validate` capability of the MCP server.

---

### 3. The MCP tool is discovered via `mcp.json`

Copilot checks the workspace’s `mcp.json` configuration file and finds something like:

```json
{
  "servers": {
    "react-validator": {
      "url": "http://localhost:3000",
      "capabilities": ["validate", "fix"]
    }
  }
}
```

This tells Copilot:

* The server name (`react-validator`)
* Its location (`http://localhost:3000`)
* What actions it supports (`validate` and `fix`)

---

### 4. Copilot sends a structured request to the MCP server

Copilot packages the current file’s code into a structured JSON payload and sends it to the `/validate` endpoint:

```json
{
  "filename": "LoginForm.jsx",
  "code": "function LoginForm() { return <div style={{color: 'red'}}>Hi!</div>; }"
}
```

You don’t have to make this request manually — Copilot handles it.

---

### 5. The MCP server processes the request

The Express-based MCP server (`server.js`) receives the request at `/validate`.

It loads the validation rules from `react.rules.json`, for example:

```json
{
  "rules": {
    "requireJSDoc": true,
    "noInlineStyles": true
  }
}
```

The server runs validation logic:

* Finds `style={{...}}` → violation of the “no inline styles” rule.
* Detects no JSDoc comment → violation of the “require JSDoc” rule.

It builds and returns a structured JSON response:

```json
{
  "passed": false,
  "issues": [
    { "rule": "noInlineStyles", "message": "Inline style detected — use external CSS." },
    { "rule": "requireJSDoc", "message": "Missing JSDoc header." }
  ]
}
```

---

### 6. Copilot interprets and summarizes the response

Copilot’s agent runtime receives the JSON and translates it into natural language feedback, such as:

> “Your component violates 2 React standards:
>
> * Inline style detected — use external CSS.
> * Missing JSDoc header.”

Copilot may then suggest a next step, for example:

> “Would you like me to fix these automatically?”

---

### 7. If you approve, Copilot calls the `/fix` endpoint

If you confirm, Copilot sends another structured request, this time to the `/fix` capability:

```json
{
  "filename": "LoginForm.jsx",
  "code": "function LoginForm() { return <div style={{color: 'red'}}>Hi!</div>; }"
}
```

The MCP server applies automated fixes based on your rules:

* Removes the inline style.
* Adds a default JSDoc header.

It returns the corrected code:

```json
{
  "fixed_code": "/**\n * Auto-added JSDoc\n */\nfunction LoginForm() { return <div className='fixed-style'>Hi!</div>; }"
}
```

---

### 8. Copilot updates the file or shows the result

Copilot replaces the old code with the fixed version or displays the changes in chat.
You now see the updated, standards-compliant component.

---

### Summary of Flow

1. You enter a natural-language prompt.
2. Copilot interprets it and identifies the correct MCP capability.
3. It sends a structured JSON request to your local MCP server.
4. The MCP server runs rule checks and returns structured results.
5. Copilot summarizes the response.
6. If fixes are available, Copilot calls the `/fix` endpoint.
7. The MCP server returns corrected code.
8. Copilot displays or applies the fixes.

This completes the full round-trip flow between the LLM (reasoning), the MCP agent runtime (orchestration), and your local MCP server (execution).
