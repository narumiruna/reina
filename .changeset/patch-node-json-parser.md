---
"reina": patch
---

Upgrade the controller and worker to Node.js 26.15.1 to fix CVE-2026-143945.
Rebuild both images and apply the new immutable worker image ID in Runtime.
The controller no longer accepts workers prepared with the previous runtime.
