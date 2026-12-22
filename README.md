# NicholasGPProxy Backend

Legacy Node.js backend for the NicholasGPProxy project. The repository contains an HTTP service, WebSocket code, a game catalog and an optional external AI integration.

## Repository layout

| [File](File) | Purpose |
| [---](---) | --- |
| [server.js](server.js) | Backend service |
| [package.json](package.json) | Node.js dependencies and runtime metadata |
| [games.html](games.html) | Game catalog interface |
| [games.json](games.json) | Catalog data |
| [THIRD-PARTY-LICENSE.txt](THIRD-PARTY-LICENSE.txt) | Third-party license information |

The backend targets Node.js 20 or newer and uses the `ws` package.

## Where to make changes

For the live game library, use [ngpmath](https://github.com/nicholasgameproductions-rgb/ngpmath). For model selection and chat features, use [NGP AI](https://github.com/nicholasgameproductions-rgb/ngp-ai). Editing this archive's catalog or AI integration will not update those deployments.

## Status

This legacy service has not been audited for public production use. Network relay functionality requires careful access controls, destination restrictions and abuse prevention. Only use network services with authorization and in accordance with applicable network policies. Any external AI provider usage can incur costs. Keep all credentials in deployment secrets, never in Git.

Nicholas Game Productions
