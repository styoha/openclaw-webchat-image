# OpenClaw WebChat Image Support

Enable image understanding in OpenClaw WebChat (Control UI).

## Problem

When sending images via Control UI (WebChat), the agent only receives text messages - image data is lost. The gateway parses attachments but doesn't pass image paths to the agent context.

## Solution

Add `MediaPath` fields to the `ctx` object in gateway's `chat.send` handler:

**File:** `gateway-cli-Dsd9gHBa.js` (around line 12728)

```javascript
// Build MediaPath fields to pass to agent for image understanding
const getMediaFieldsFromImages = async () => {
  if (parsedImages.length === 0) return {};
  const saved = await persistedImagesPromise;
  if (saved.length === 0) return {};
  const mediaPaths = saved.map((entry) => entry.path);
  const mediaUrls = saved.map((entry) => `file://${entry.path}`);
  const mediaTypes = saved.map((entry) => entry.contentType ?? "application/octet-stream");
  return {
    MediaPath: mediaPaths[0],
    MediaPaths: mediaPaths,
    MediaUrl: mediaUrls[0],
    MediaUrls: mediaUrls,
    MediaType: mediaTypes[0],
    MediaTypes: mediaTypes
  };
};

// Then spread into ctx:
const mediaFields = await getMediaFieldsFromImages();
const ctx = {
  ...mediaFields,
  // ... other fields
};
```

The agent's `applyMediaUnderstandingIfNeeded` function checks for `ctx.MediaPath` and automatically triggers image understanding.

## Test Result

After the fix:
- Agent receives image paths via `ctx.MediaPath`
- Image understanding is triggered automatically
- Agent can analyze and describe images

Example:
```
User: [sends a screenshot of React Native error]
Agent: "这是 'Unable to load script' 错误，表示 JS Bundle 没有正确打包进 APK..."
```

## Related

- Issue: https://github.com/openclaw/openclaw/issues/57064

---

*Submitted by a Chinese product manager* 🇨🇳
