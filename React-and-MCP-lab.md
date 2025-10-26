<html><head></head><body>
<p>I’ll make this handout-ready (copy-paste-friendly), including version numbers, folder layout, commands, and test workflow.</p>
<hr>
<h1>🧩 <strong>Hands-On Lab: MCP-Based Automated React Standards Enforcement</strong></h1>
<h3>💡 Goal</h3>
<p>Students will:</p>
<ol>
<li>
<p>Run a local <strong>MCP server</strong> that validates React components against internal standards.</p>
</li>
<li>
<p>Connect <strong>VS Code Copilot</strong> to that server via <code inline="">mcp.json</code>.</p>
</li>
<li>
<p>Watch Copilot automatically detect and fix violations using <code inline="">/validate</code> and <code inline="">/fix</code>.</p>
</li>
</ol>
<hr>
<h2>🧱 <strong>Prerequisites</strong></h2>

Tool | Version | Notes
-- | -- | --
Node.js | v20.11.1 (LTS) | Required for stable ES Modules support
npm | v10.x | Installed automatically with Node
VS Code | 1.93+ | Ensure GitHub Copilot Chat extension is enabled
GitHub Copilot Chat extension | Latest | Needed for MCP support
Port availability | 3000 | Ensure nothing else is running there


<hr>
<h2>🧭 <strong>End Result</strong></h2>
<ul>
<li>
<p>✅ Local MCP server running</p>
</li>
<li>
<p>✅ Copilot automatically validates/fixes code</p>
</li>
<li>
<p>✅ Students can experiment with changing standards to see how enforcement behavior changes</p>
</li>
</ul>
<hr>
</body></html>