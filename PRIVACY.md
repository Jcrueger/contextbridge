# Privacy Policy — ContextBridge: AI Chat Handoff

**Effective Date:** December 2026

**ContextBridge: AI Chat Handoff** is built with a strict **100% local-first** architecture:

1. **No Data Collection:** ContextBridge does not collect, log, sell, or transmit your conversations, browsing history, personal information, or custom endpoints to any developer server.
2. **Local Storage Only:** All captured Context Capsules, custom AI endpoints, and theme settings are stored exclusively in your browser's local storage (`chrome.storage.local` / `browser.storage.local`).
3. **On-Demand Active Tab Access:** ContextBridge uses `activeTab` and `scripting` permissions **only** when you explicitly click **Capture Active Chat** or **Inject into Active Chat**. It never runs background scrapers or injects scripts automatically.
4. **Optional Community Directory Refresh:** Clicking **Refresh Community** fetches the public static JSON file at `https://raw.githubusercontent.com/Jcrueger/contextbridge/main/endpoints.json` (strictly read-only; no personal data is sent).
5. **Contact / Support:** Open an issue at https://github.com/Jcrueger/contextbridge.
