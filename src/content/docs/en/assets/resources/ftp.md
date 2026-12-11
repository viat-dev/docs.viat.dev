---
title: "FTP / FTPS resource"
description: "Direct file operations against an FTP or FTPS server (plaintext, explicit AUTH TLS/STARTTLS, or implicit TLS over workspace rustls). Credentials stay on the platform; scripts call list/get/put/delete/mkdir/rename/stat over the broker RPC. Not SFTP/SSH and not a file-watch trigger."
doc_id: resource.ftp
verified_release: '1.1.0'
channel: stable
contract_ids: [resource.ftp]
---

# FTP / FTPS resource

Direct file operations against an FTP or FTPS server (plaintext, explicit AUTH TLS/STARTTLS, or implicit TLS over workspace rustls). Credentials stay on the platform; scripts call list/get/put/delete/mkdir/rename/stat over the broker RPC. Not SFTP/SSH and not a file-watch trigger.

Verified against stable Viat 1.1.0. Examples use synthetic values/provider stubs; they were not executed, connected to live services or used to send messages. Start with the [resource overview](index.md).

## Prerequisites and permissions

Provision an FTP/FTPS account restricted to its intended directory tree and allow API-node TCP access to both the control port and the server passive data-port range. For explicit/implicit FTPS, ensure the server certificate chain is trusted by OS native root certificates (matching the workspace rustls trust policy). Use an isolated fixture server for examples.

## Complete configuration fields

Required describes structural parsing; conditional provider/backend requirements, runtime defaults and limitations follow below. Use null only where the type allows it. Numeric storage bounds do not imply every value is operationally valid. Do not rely on unknown-key dropping to detect typos.

### `plain`

| Field | Type / allowed values | Required | Omitted default | Constraints | Meaning |
| --- | --- | --- | --- | --- | --- |
| `plain.base_path` | string / null | no; may be conditional | no explicit default; see rules | — | Optional remote base directory prepended to relative FTP paths; rejects .. and backslashes. |
| `plain.host` | string | yes | — | — | Server hostname/IP, not a URL or credential. |
| `plain.port` | integer | no; may be conditional | `21` | minimum: 0; format: "uint16"; 0–65535 | TCP port. Explicitly supply it where required; TLS does not infer a port. |
| `plain.tls` | FtpTls | no; may be conditional | `"explicit"` | — | Connection transport mode; see provider-specific requirements below. |

#### `FtpTls`

Allowed shape/values: `"none" / "explicit" / "implicit"`.

### `secret`

| Field | Type / allowed values | Required | Omitted default | Constraints | Meaning |
| --- | --- | --- | --- | --- | --- |
| `secret.password` | string | no; may be conditional | `""` | — | Account password/app password, never a plaintext config setting. |
| `secret.username` | string | no; may be conditional | `""` | — | Account name; optional/anonymous rules differ by kind. |

## Runtime rules, defaults and limits

host is required, nonblank, and must not contain whitespace or control characters; VIAT_OUTBOUND_DENY_PRIVATE is enforced on both save (including IPv4/IPv6 literals) and resolved connect IPs. port defaults to 21 and cannot be zero (use 990 conventionally for implicit FTPS). tls defaults to explicit; allowed values are none (plaintext), explicit (AUTH TLS + post-login PBSZ 0/PROT P per RFC 4217), and implicit (TLS on connect + post-login PBSZ 0/PROT P). base_path is optional and rejects control characters, backslashes and ..; when set, all caller paths resolve beneath base_path and destructive operations refuse targeting base_path itself. username/password default empty (empty username connects as anonymous) and reject CR/LF/NUL.

Data connections use EPSV first with automatic PASV fallback and always dial the control socket peer IP (ignoring any IP embedded in a PASV tuple to avoid NAT issues and FTP bounce/SSRF). Buffered get/put payloads cross the worker RPC base64-encoded and are capped by VIAT_S3_HELPER_MAX_BYTES (default 8 MiB). For larger managed files with database metadata and streaming HTTP downloads, use a storage resource with backend: ftp. list prefers MLSD and falls back to Unix/DOS LIST; stat prefers MLST and falls back to SIZE/MDTM/CWD.

## Permissions, identity and save semantics

Management API requires platform authentication and project membership. List/show require membership; create, PUT, PATCH, Test, refresh, copy and delete require an effective project Owner/Admin/Developer role; the lower-privilege operator role cannot write. Management access grants neither upstream privileges nor runtime s3/file/row-policy access. MCP exposes only its actual listed tools; a resource schema is not a full MCP CRUD interface.

- Create: `POST /projects/{slug}/resources`, body `{name,folder?,kind,plain,secret}`. name is 1–64 bytes without /; system is reserved. Omitted/empty folder means root; otherwise [A-Za-z0-9_-]+ segments, at most 8 levels/255 bytes, no leading/trailing/repeated /.
- Identity is project-local `(folder,name)`, not a global bare name. Duplicate names may exist in different folders. Use `/resources/{name}?folder=team` to locate detail routes explicitly; CLI uses `team/name`. Script bare names resolve own folder, root, then globally unique name; qualify cross-folder references, using Python `getattr(ctx.resources, "team/name")` or TypeScript `ctx.resources["team/name"]`, not a property chain.
- PUT fully replaces: resend correct kind, complete plain and all secret values to retain; show masks cannot recover them. PATCH fixes kind; omitted plain preserves it, supplied plain replaces the entire document (not a deep merge); secret overlays only supplied fields, retaining omitted fields. Folder moves recheck references at the new anchor.
- Clear an optional secret by explicit null (only nullable fields) or empty string (only fields allowing empty). Required/conditionally required fields cannot be cleared. To clear optional plain fields, send complete plain without them so defaults/absence take effect. Null is not universal and *** is never an old-secret value.
- `$keep` is a PATCH/repo sentinel only at **top-level plain fields**, retaining an existing server value even for numeric/boolean fields. It cannot initialize a new resource or missing field. Nested `$keep` is not a deep-merge instruction.
- Repo file `resources/<folder>/<name>.yaml` carries folder through its path, with a bare name inside. `viat pull` writes string `$secret` placeholders for secret fields; `viat push` removes them (also accepts legacy !secret tags) and PATCHes existing resources, never using markers as credentials. Safely supply real required secrets before creating a new resource; a placeholder cannot create credentials. Top-level allowed_authorizers is repo access-sync metadata, not something to insert into plain arbitrarily.

The `$secret` placeholder differs from a credential reference: `{"$secret":"name"}` names another secret resource in supported config/cloud positions; HTTP/GraphQL string headers use the entire `"$secret:name"` value. These are not plaintext credentials. Save/read/export retain references; use resolves them. Targets resolve relative to the consuming resource folder and must already exist with kind secret. No substring interpolation.

Public responses contain resource identifiers, kind, folder, plain and a secret summary, never secret values. Summary *** denotes declared fields, not proof every optional credential is populated. Plain is readable/exportable; secret uses the deployment encrypted backend. Published script/dependency code follows snapshot rules: uses is frozen unless (live), not blanket live on every run. Resource projection, broker operations and explicit live secret IO are different boundaries.

## Script secret boundary

Provider credential/private material is applied by the platform’s broker operation, not handed to the script helper. Do not use removed r.secret/r.auth_headers patterns. Plain literal headers/config remain visible: use references in supported positions.

## Minimal configuration: management API / CLI file

This create-request JSON is also valid YAML for `resource.yaml` and the real CLI command below. Domains/credentials are fixtures; replace them and satisfy prerequisites before real use. Never commit a file containing actual secrets.

```json
{
  "name": "demo",
  "folder": "",
  "kind": "ftp",
  "plain": {
    "host": "ftp-stub.example.test",
    "port": 21,
    "tls": "explicit",
    "base_path": "/uploads"
  },
  "secret": {
    "username": "fixture-user",
    "password": "fixture-password-not-a-credential"
  }
}
```

```sh
viat project select <slug>
viat resource create --file resource.yaml
viat resource show demo --json
```

Equivalent API: `POST /projects/{slug}/resources`, relative to the instance management API root, with the body above. Expect the saved public resource and masked summary, not echoed secrets; an existing fixture name conflicts with 409. For repo sync omit folder and put it in `resources/demo.yaml`; `viat push` synchronizes complete plain and non-placeholder secret fields. Saving does not prove every remote operation works.

## SDK operations and examples

Python: list(path=None) → {entries:[{name,path,kind,size,modified}]}, get(path) → bytes, get_text(path,encoding="utf-8") → str, put(path,data,create_dirs=False) → {path,size}, delete(path,is_dir=False) → {deleted:true,path}, mkdir(path,recursive=False) → {path}, rename(from_path,to_path) → {from,to}, stat(path) → {exists,name,path,kind,size,modified}. TypeScript: list(path?), get(path) → Uint8Array, getText(path) → string, put(path,data,{createDirs?}), delete(path,{isDir?}), mkdir(path,{recursive?}), rename(from,to), stat(path). Lua: list/get/get_text/put/delete/mkdir/rename/stat (put/delete/mkdir accept a boolean or options table). Rust SDK: ctx.ftp("demo") provides typed list/get/get_text/put/put_with_dirs/delete/rmdir/mkdir/rename/stat. Credentials are never injected into the worker.

Both complete scripts declare the same root resource demo. Use only an approved fixture run. Writes, sends, builds and deletion are not dry-run.

### Python

```python
# @resource demo
from viat import ctx

def main():
    entries = ctx.resources.demo.list("/")["entries"]
    return {"count": len(entries)}
```

### TypeScript

```typescript
// @resource demo
import { ctx } from "viat";

export async function main() {
  const { entries } = await ctx.resources.demo.list("/");
  return { count: entries.length };
}
```

### Rust

The verified Rust surface uses generic `ctx.resource(name).call(op,req)` (library uses `ctx.library`), not invented Python-shaped methods. This shows the corresponding protocol operation and returns its raw result, which can differ from the composite example above.

```rust
// @resource demo
use serde_json::{json, Value};
use viat::{Ctx, Error};

fn main() {
    viat::serve(|ctx: &Ctx, _args: Value| -> Result<Value, Error> {
        ctx.ftp("demo").list(Some("/"))
    });
}
```

Shell has JSON environment projection, not method-decorated ctx.resources; these methods are not shell functions. Binary programs can implement corresponding worker-protocol RPC, not automatically Python/TypeScript methods. The sql lane supports the four SQL kinds; viat_gql only PostgreSQL/MySQL/SQLite; graphql targets remote graphql; llm targets llm. Unsupported lane/kind combinations are not automatically adapted.

### Expected result

Lists entries under base_path (or login directory when base_path is unset) without modifying remote files. put/delete/mkdir/rename apply real changes on the server.

## Test behavior and side effects

Connects over TCP/TLS, logs in with the configured credentials, verifies CWD base_path when set (otherwise sends NOOP), and closes with QUIT. Does not upload or delete files, nor prove write permissions.

Management API: `POST /projects/{slug}/resources/{name}/test?folder=`; CLI: `viat resource test demo`. Inspect body ok: connection failures normally still return HTTP 200 `{ok:false,error:"…"}`, possibly with schema_warnings. Status alone is insufficient; CLI exits nonzero on failure. Run only after approving network/filesystem effects.

## Common failures and recovery

resource.ftp.empty_host/bad_host/bad_port/bad_base_path/bad_credentials: fix save input. TLS handshake failures require matching tls mode/port and OS-trusted certificates (never silently downgrade to tls:none on untrusted networks). 530/550 errors come from upstream auth/permissions/missing paths; size limit failures require smaller payloads or switching to a storage(backend:ftp) resource.

Management errors normally use {error,message}. DTO resource.&lt;kind&gt;.* identifiers often occur in the message of 400 bad_request, not the top-level error; they are not a universal enum returned by every runtime helper. For 401 restore platform auth, 403 check effective project role/runtime rules, 404 check folder/name, 409 resolve duplicate identity or resource_in_use references. Distinguish upstream refusals from platform refusals and determine whether work might already have applied before retrying.

## Production pitfalls and cleanup

Prefer explicit or implicit FTPS over plaintext FTP; restrict accounts to dedicated directories and set base_path. Because FTP has no atomic multi-file transactions, use temp names + rename when consumers poll for complete files. Deleting this resource does not remove remote files or revoke server accounts.

General removal: disable callers, proxy/CRUD targets and related triggers, migrate dependencies and retain required evidence; then use `viat resource delete demo` or DELETE on the detail route. For 409 resource_in_use rebind/remove named endpoint holders first; do not bypass references. Removing an asset is not revoking third-party credentials, deleting external data or undoing prior side effects.

## Related resources

- [Managed storage resource](storage.md)
- [S3 resource](s3.md)
- [Resource overview](index.md)

## Verification basis

Pinned contract: `contracts/1.12.0/resources.json` → `resource.ftp`。

Reviewed implementation (product-repository-relative paths): viat-core/src/types/resource.rs (KindSpec/Plain/Secret); viat-api/src/dto.rs (normalization/validation); viat-api/src/handlers/resources.rs (CRUD/Test); viat-runtime/src/resource_io.rs, resources_json.rs, python.rs, typescript.rs; viat-api/src/runner/broker.rs; viat-cli/src/main.rs and repo/resources.rs; viat-core/src/types/snapshot.rs.
