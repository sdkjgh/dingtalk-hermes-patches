# DingTalk File Send — Hermes Agent Patches

Add **bidirectional file support** for the DingTalk adapter in Hermes Agent:

- **Receive** (User→AI): User sends DOCX/Excel files, AI can read and analyze them ✅
- **Send** (AI→User): AI replies with file attachments, user can download them ✅

## Patches

| Patch | File | Lines | Description |
|-------|------|-------|-------------|
| `dingtalk-send-document.patch` | `gateway/platforms/dingtalk.py` | 204 | Add `send_document()` method — upload + deliver files via DingTalk Robot API |
| `runpy-nonstream-media-delivery.patch` | `gateway/run.py` | 27 | Fix non-streaming response path — MEDIA: tags now deliver files instead of showing raw text |
| `basepy-media-path-validation.patch` | `gateway/platforms/base.py` | 13 | Add file existence check to `extract_media()` — prevent false-positive path matches |

## Send Flow

1. Obtain DingTalk API access token via `_get_access_token()`
2. Upload file via `POST /v1.0/robot/upload/media` (multipart, httpx)
3. Get returned `mediaId`
4. Determine chat type:
   - **Group chat** → `OrgGroupSendRequest`, `open_conversation_id=chat_id`
   - **DM** → `BatchSendOTORequest`, `user_ids=[sender_staff_id]`
5. Optional caption appended as separate text message
6. On any failure → graceful fallback to text stub

## Receive Flow

The existing `_IncomingHandler` bridges DingTalk `msgtype="file"` payloads into the standard processing pipeline via a synthetic `_SyntheticRichText` object, supporting `downloadCode`/`fileName`/`fileId`/`spaceId` fields.

## Applying Patches

```bash
# Assuming Hermes Agent is at ~/.hermes/hermes-agent
cd ~/.hermes/hermes-agent
git apply /path/to/dingtalk-send-document.patch
git apply /path/to/runpy-nonstream-media-delivery.patch
git apply /path/to/basepy-media-path-validation.patch
```

### Revert Patches

```bash
cd ~/.hermes/hermes-agent
git checkout -- gateway/platforms/dingtalk.py gateway/run.py gateway/platforms/base.py
```

### Post-Merge Hook (Auto-Restore)

A `.git/hooks/post-merge` script can auto-apply these patches after every `git pull`:

```bash
#!/bin/bash
PATCH_DIR="/path/to/patches"
cd ~/.hermes/hermes-agent
for p in "$PATCH_DIR"/*.patch; do
  if git apply --check "$p" 2>/dev/null; then
    git apply "$p" && echo "Applied: $(basename $p)"
  fi
done
```

## API Details

| Endpoint | Method | Auth |
|----------|--------|------|
| `POST /v1.0/robot/upload/media` | Upload file | `x-acs-dingtalk-access-token` header |
| `OrgGroupSend` (SDK) | Send to group | Robot SDK with token |
| `BatchSendOTO` (SDK) | Send to DM | Robot SDK with token |

File message key: `sampleFile` with payload `{"mediaId": "...", "fileName": "...", "fileType": "..."}`
