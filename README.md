# NicholasGPProxy Backend

Legacy Node.js backend for the NicholasGPProxy project. The repository contains an HTTP service, WebSocket code, a game catalog and an optional external AI integration.

## Repository layout

| File | Purpose |
| --- | --- |
| server.js | Backend service |
| package.json | Node.js dependencies and runtime metadata |
| games.html | Game catalog interface |
| games.json | Catalog data |
| THIRD-PARTY-LICENSE.txt | Third-party license information |

The backend targets Node.js 20 or newer and uses the `ws` package. This is separate from the current [NGP AI](https://github.com/nicholasgameproductions-rgb/ngp-ai) and [ngpmath](https://github.com/nicholasgameproductions-rgb/ngpmath) projects.

## Status

Legacy code; not audited for public production use. Network relay functionality requires careful access controls, destination restrictions and abuse prevention. Only use network services with authorization and in accordance with applicable network policies. Any external AI provider usage can incur costs. Keep all credentials in deployment secrets, never in Git.

Nicholas Game Productions
