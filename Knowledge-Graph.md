**English** · [简体中文](简体中文) · [中文版：知识图谱](知识图谱)

The `knowledge_graph` tool lets the model execute Neo4j Cypher. It is useful for recording entities, relationships and decisions as a graph, or for querying/writing an existing graph.

The current version supports **Neo4j only**.

## 1. Prepare Neo4j

If you do not have Neo4j locally, run it with Docker:

```bash
docker run --name ai-chat-neo4j \
  -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/your_password \
  -d neo4j:5
```

- Neo4j Browser: <http://localhost:7474>
- Bolt endpoint: `bolt://localhost:7687`
- First login: user `neo4j`, password from `NEO4J_AUTH`

Use a dedicated instance and account in production; do not reuse a development database.

## 2. Enable the tool

1. **Tools** in the top toolbar.
2. Turn on **Knowledge Graph**.
3. Expand **Knowledge Graph Engine** and confirm `Neo4j`.
4. Close the panel.

This writes `config.selected_tools` and `config.kg_engine`.

## 3. Configure the connection

The Neo4j URI, user and password have **no settings UI**; edit `config.json` in the app data directory:

```json
{
  "kg_engine": "neo4j",
  "neo4j_uri": "bolt://localhost:7687",
  "neo4j_user": "neo4j",
  "neo4j_password": "your_password"
}
```

Steps:

1. **Fully quit AI Chat** (not just close the window).
2. Open `config.json`:

   | Platform | Path |
   | --- | --- |
   | Windows | `%LOCALAPPDATA%\ai-chat\config.json` |
   | macOS | `~/Library/Application Support/ai-chat/config.json` |
   | Linux | `~/.local/share/ai-chat/config.json` |

3. Fill in the four fields and save.
4. Start the app again.

> Do not click **Save Changes** in Settings before editing the file: the settings panel writes the in-memory config back and overwrites your edit. The order is quit → edit → start.

Defaults when a field is missing:

| Field | Default |
| --- | --- |
| `kg_engine` | `neo4j` |
| `neo4j_uri` | `bolt://localhost:7687` |
| `neo4j_user` | `neo4j` |
| `neo4j_password` | empty |

## 4. Test

Ask the model to run a read-only query:

```text
Use knowledge_graph to execute: MATCH (n) RETURN count(n) AS nodes
```

If the connection fails, the tool returns `Failed to connect to neo4j: ...`; if execution fails, `Error executing neo4j query: ...`.

You can also verify the connection and password in Neo4j Browser first.

## 5. Current capabilities and limits

The tool currently:

1. connects with `neo4j_uri` / `neo4j_user` / `neo4j_password`;
2. executes the Cypher the model provides;
3. returns an execution status string.

It **does not parse result rows back to the model**. That means:

- writes (`CREATE` / `MERGE` / `SET`) can be confirmed by the status;
- reads (`MATCH ... RETURN`) mainly confirm the statement ran; inspect rows in Neo4j Browser;
- do not expect the model to reason over returned rows yet.

For full graph analysis in the conversation, use `run_cmd` / `run_shell` with `cypher-shell`, or query in Neo4j Browser and paste the result back into the chat.

## 6. Cypher examples

```cypher
// Count nodes
MATCH (n) RETURN count(n) AS nodes;

// Create a project and module
MERGE (p:Project {name: "ai-chat"})
MERGE (m:Module {name: "mcp"})
MERGE (p)-[:HAS_MODULE]->(m);

// Query modules of a project
MATCH (p:Project {name: "ai-chat"})-[:HAS_MODULE]->(m)
RETURN m.name;

// Delete a relationship
MATCH (p:Project {name: "ai-chat"})-[r:HAS_MODULE]->(m:Module {name: "mcp"})
DELETE r;
```

## 7. Security

- `knowledge_graph` executes **arbitrary Cypher**, including writes and deletes. Use a least-privilege account.
- Create a dedicated Neo4j user for the app; do not use an admin account.
- If you only need reads, restrict the user/database permissions on the Neo4j side.
- `config.json` stores the password in plaintext (like the API key). Do not commit it or place it in a shared folder.
- Do not expose a production graph database to the public internet; use local Bolt or a VPN.
- Back up Neo4j regularly.

## 8. FAQ

| Symptom | Check |
| --- | --- |
| `Failed to connect to neo4j` | Is Neo4j running? Is port 7687 mapped? Is the URI `bolt://` or `neo4j://`? |
| Authentication failed | User/password; did `NEO4J_AUTH` change? Are you connecting to the right instance? |
| Tool does not appear | Is **Knowledge Graph** enabled? Does the model support tool calling? |
| Config changes do not take effect | Fully quit and restart; did the settings panel overwrite the file? |
| Query succeeds but no rows are shown | This version returns only execution status; inspect rows in Neo4j Browser |
| Docker container exits immediately | Check `docker logs ai-chat-neo4j`; password rules/format |
| Remote connection times out | Firewall, security group, Bolt port, TLS |
