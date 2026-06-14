# Deploy assets

Static files used during LuisCore deploy cycles (nginx fallback / maintenance).

## maintenance.html

Shown when the main app is rebuilding (HTTP 502). Copy to the server nginx error page path after merge.

**Do not** link to `/admin/queue/chat` on this page — operator chat is not a public entry point.
