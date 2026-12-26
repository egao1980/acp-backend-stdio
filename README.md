# acp-backend-stdio

stdio transport for [`acp-protocol`](https://github.com/egao1980/acp-protocol):
newline-delimited JSON-RPC 2.0 over the agent process's stdin / stdout, through
`rpc-backend-stdio`. This is the transport editors (Zed, Emacs agent-shell, …)
use to launch an ACP agent.

Brief: [cl-stack/docs/capabilities/acp.md](https://github.com/egao1980/cl-stack/blob/main/docs/capabilities/acp.md).

Status: **0.1.2** (ACP-1; 0.1.2: notifying an agent that exited reports its exit code, as a request does, #5; 0.1.1: requests a client pipelines after `initialize` are handled after it, egao1980/cl-stack-code#45): `serve-acp-agent`, `stop-acp-agent`,
`spawn-acp-agent`, `connect-acp-streams`, `wait-acp-connection`,
`close-acp-connection`. The rules are in the header of `src/backend.lisp`;
the tests run the scripted agent in-process over pipes and as a child SBCL.
