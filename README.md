# OCI Object Browser 2 — SDK edition

Local bucket and object management using Oracle's official JavaScript SDK. The server signs REST API requests directly; OCI CLI and Python are not used or required.

## Portable Windows package

1. Extract the entire ZIP to a writable folder on Windows x64.
2. Double-click **Start.cmd**. Node.js and the OCI SDK dependencies are bundled; no npm install is required.
3. Keep the terminal open. The launcher opens your browser at a local `http://127.0.0.1` address. Ctrl+C stops the app.
4. Select an OCI configuration profile and region, then click **Connect to OCI**. Choose a compartment or enter its OCID, load buckets, and select one.

The default port is 3210. If occupied, the launcher selects a free port. Open the printed URL. A `file://` HTML page cannot run the SDK server; always use the launcher.

On macOS/Linux, install Node.js 22+ and run `sh start.sh`. On Windows ARM64 use a compatible Node.js installation and `node launcher.mjs`. The bundled executable is Windows x64 only.

## Credentials

The SDK reads your existing `~/.oci/config` and referenced PEM key files. A config previously created for OCI CLI can be reused; the CLI itself does not need to be installed. API signing key and configured security-token profiles are supported by the SDK config provider. Expired credentials must be renewed through your normal authentication process. Instance/resource principal authentication is not implemented in this app.

For a new API signing key setup, use Oracle's [SDK configuration guide](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/sdkconfig.htm). Example (placeholders only):

```ini
[DEFAULT]
user=ocid1.user.oc1..REPLACE
fingerprint=REPLACE_WITH_KEY_FINGERPRINT
tenancy=ocid1.tenancy.oc1..REPLACE
region=eu-frankfurt-1
key_file=C:\Users\YOUR_USER\.oci\oci_api_key.pem
```

Use the equivalent absolute PEM path on macOS/Linux. The profile must contain its default region; the UI can override it. Private keys, passphrases, and tokens stay in the server process and are never returned to the browser. No credentials are included in the ZIP.

Set a custom config file before starting:

```powershell
$env:OCI_CONFIG_FILE = 'C:\path\to\config'
.\Start.ps1
```

`OCI_CLI_CONFIG_FILE` remains a compatibility alias for the config path only. CLI auth, executable, and other CLI-specific environment settings are not used. Optional `PORT` selects a specific port; `OCI_BROWSER_NO_OPEN=1` suppresses automatic browser opening.

## Operations and transfers

- Discover compartments and buckets with full SDK pagination.
- Browse objects and virtual folders, 200 objects per page; **Load more** appends the next page.
- Create private buckets and delete empty buckets. Deletion never automatically empties a bucket.
- Upload multiple files with configurable part size (11–51,200 MiB) and parallelism (1–32). Defaults: 128 MiB and four parallel parts.
- Files larger than the part size use SDK CreateMultipartUpload / UploadPart / CommitMultipartUpload calls. Each part streams from disk with bounded concurrency, up to three attempts for transient stream failures, and ordered ETags at commit. Smaller or empty files use PutObject.
- Existing objects are protected by `ifNoneMatch: '*'` on single puts and multipart creation/commit unless replacement is explicitly enabled and confirmed.
- Failed multipart operations wait for active workers and attempt AbortMultipartUpload. If cleanup fails, transfer details include the upload ID for manual cleanup. Abrupt process termination may still leave uncommitted multipart uploads in OCI.
- Downloads stream directly from the SDK to the browser without staging the full object on disk or in JavaScript memory.
- Object deletion requires confirmation. Versioned buckets may retain older versions or create delete markers. Version management and archive restoration are outside this app's scope.

Browser uploads are streamed to system temp files before SDK transfer. Ensure enough temp disk space for selected uploads. Files are deleted after normal success or failure; abrupt termination can leave `oci-browser-*` temp directories. Keep the server running until jobs finish. Jobs are kept in memory and reset on restart; resume/cancel is not implemented.

The server permits three simultaneous transfers. Additional requests fail with a visible retry message. IAM permissions, retention policies, legal holds, and OCI limits still apply. If compartment discovery is denied, enter a compartment OCID manually.

## Development and verification

The package pins `oci-common`, `oci-objectstorage`, and `oci-identity` in `package-lock.json`. To restore source dependencies, run `npm ci --ignore-scripts` with Node.js/npm installed. Dependencies are already included in the portable ZIP.

```powershell
node --test
```

Tests substitute SDK clients and cover HTTP request boundaries, object response normalization, pagination, binary upload/download fidelity, part concurrency and ordering, conditional writes, retry streams, multipart cleanup, and meaningful service errors. Tests do not mutate OCI. Live verification uses read-only namespace/bucket/object requests.

The server binds to IPv4 loopback, validates Host and Origin, and requires a session token for mutations. This is a local single-user application. Other local processes can access it; keep it local rather than publishing it through a proxy.

## Included licenses

`runtime/NODE-LICENSE.txt` contains the bundled Node.js runtime licenses. SDK and transitive dependency licenses are included in their respective `node_modules` package directories.
