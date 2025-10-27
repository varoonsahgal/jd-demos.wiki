---

# MCP-Based Automated React Standards Enforcement

## Goal

In this exercise, you’ll build and run a **Model Context Protocol (MCP) server** that automatically validates and fixes React components according to defined coding standards.
You’ll then connect **GitHub Copilot in VS Code** to this server, so Copilot can both **check** and **auto-fix** your code in real time.

---

## Step 1: Install Prerequisites

Before starting, make sure you have the following installed:

* **Node.js v20.11.1** (LTS or newer)
* **npm v10.x** (included with Node)
* **Visual Studio Code 1.93 or newer**
* **GitHub Copilot Chat extension**
* A free TCP port, such as `3000`, available

---

## Step 2: Set Up the Project

1. Create a new folder and open it in VS Code.

   ```bash
   mkdir react-mcp-validator
   cd react-mcp-validator
   code .
   ```

2. Initialize a Node.js project:

   ```bash
   npm init -y
   ```

3. Install dependencies:

   ```bash
   npm install express@4.19.2 body-parser@1.20.2
   ```

4. Inside the project folder, you’ll create three files:

   * `server.js` – your MCP server logic
   * `react.rules.json` – your standards definition file
   * `mcp.json` – the configuration that lets VS Code Copilot discover and use your server

---

## Step 3: Configure the Project

Open `package.json` and replace its contents with the following:

```json
{
  "name": "react-mcp-validator",
  "version": "1.0.0",
  "type": "module",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.19.2",
    "body-parser": "^1.20.2"
  }
}
```

Adding `"type": "module"` allows Node to use modern `import` syntax.

---

## Step 4: Define the React Standards

Create a file called `react.rules.json` and add:

```json
{
  "rules": {
    "requireJSDoc": true,
    "noInlineStyles": true,
    "componentNaming": "PascalCase",
    "enforceFunctional": true
  }
}
```

This file defines the coding rules that the MCP server will enforce.
You can modify this file at any time — the server will reload and apply new standards automatically when restarted.

---

## Step 5: Build the MCP Server

Create a file named `server.js` and paste this code:

```js
import express from "express";
import bodyParser from "body-parser";
import fs from "fs";

const app = express();
app.use(bodyParser.json());

const rules = JSON.parse(fs.readFileSync("./react.rules.json", "utf-8"));

// Validate endpoint
app.post("/validate", (req, res) => {
  const { filename, code } = req.body;
  const issues = [];

  if (rules.rules.noInlineStyles && code.includes("style={{")) {
    issues.push({
      rule: "noInlineStyles",
      message: "Inline style detected — use external CSS."
    });
  }

  if (rules.rules.requireJSDoc && !code.includes("/**")) {
    issues.push({
      rule: "requireJSDoc",
      message: "Missing JSDoc header."
    });
  }

  res.json({
    filename,
    passed: issues.length === 0,
    issues
  });
});

// Fix endpoint
app.post("/fix", (req, res) => {
  const { code } = req.body;
  let fixedCode = code;

  fixedCode = fixedCode.replace(/style=\{\{[^}]+\}\}/g, "className='fixed-style'");

  if (!fixedCode.includes("/**")) {
    fixedCode = "/**\n * Auto-added JSDoc\n */\n" + fixedCode;
  }

  res.json({ fixed_code: fixedCode });
});

const PORT = 3000;
app.listen(PORT, () => console.log(`✅ MCP React Validator running on http://localhost:${PORT}`));
```

This server provides two capabilities:

* `/validate` checks code for rule violations.
* `/fix` automatically rewrites code to comply with the standards.

---

## Step 6: Run the Server

Start the server using:

```bash
npm start
```

You should see the message:

```
✅ MCP React Validator running on http://localhost:3000
```

---

## Step 7: Connect Copilot to the MCP Server

Create a new file called `mcp.json` in the project root and add:

```json
{
  "servers": {
    "react-validator": {
      "url": "http://localhost:3000",
      "description": "Validates and fixes React components against internal standards",
      "capabilities": ["validate", "fix"]
    }
  }
}
```

Open the folder in VS Code with Copilot enabled.
Copilot will detect the MCP server automatically and register it as an available tool.

If Copilot doesn’t pick it up immediately, reload the VS Code window or restart the Copilot Chat extension.

---

## Step 8: Test the Validator

Create a new file called `BadComponent.jsx` and add this code:

```jsx
function badcomponent() {
  return <div style={{ color: "red" }}>Hello!</div>;
}
export default badcomponent;
```

Open Copilot Chat and type using Ask mode and Claude as the LLM:

> “Validate this component using the MCP React Validator.”

You should see output like:

```
🚫 Inline style detected — use external CSS.
🚫 Missing JSDoc header.
```

Now type:

> “Fix this component per company React standards.”

Copilot will call the `/fix` endpoint and return the corrected version:

```jsx
/**
 * Auto-added JSDoc
 */
function Badcomponent() {
  return <div className='fixed-style'>Hello!</div>;
}
export default Badcomponent;
```

BTW, How does Copilot know to call the fix endpoint?  Read here for more details: https://github.com/varoonsahgal/jd-demos/wiki/How-Copilot-knows-which-endpoints-to-call


---

## Step 9: Experiment with Rules

Try editing `react.rules.json` — for example, set `"noInlineStyles": false`.
Restart the server and re-run validation.
You’ll notice that inline styles are no longer flagged.

This demonstrates how the rules file controls the MCP’s behavior without needing to change any code.

---

## Step 10: Reflection

By completing this exercise, you’ve built a working MCP server that:

* Defines and enforces custom React standards
* Communicates with Copilot through the MCP protocol
* Can validate or automatically fix code in real time

In a real engineering environment, these same patterns can enforce company-wide standards, perform linting, and even integrate into CI pipelines for automated validation.

---