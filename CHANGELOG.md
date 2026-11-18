# Phuppi Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.9.0] - 2026-11-06
### Added
- P2P relay fallback - P2P sharing (both "Send Files" and "Receive Files") now works over the internet, not only on the same network. When two browsers cannot open a direct WebRTC connection (mobile networks, carrier-grade NAT, strict firewalls), the transfer continues automatically through a small store-and-forward relay on the Phuppi server after about 10 seconds. It needs nothing beyond PHP and HTTPS, so it runs on budget FTP-only hosting (no TURN server, WebSockets or cron).
  - End-to-end encrypted: files are encrypted in the browser with AES-GCM and the key travels in the share link's `#fragment`, which browsers never send to the server. The server only ever stores encrypted batches. **Share links now end in `#k=...`; keep the complete link (and QR code) when passing it on.** A link without the key still connects directly when it can, otherwise the page says the relay needs the complete link.
  - Fast sender, slow recipient: the server buffers the encrypted data ahead of the recipient (up to the Settings > P2P Relay limit per share, default 1 GB), so a sender on a fast connection uploads at its own speed instead of the recipient's, then waits only if the buffer fills. The browser uploads several 1 MB batches at once. Each batch is deleted as soon as the recipient confirms it, so server use stays bounded and any file size works. Idle channels are cleaned up automatically.
  - Uses your storage connector: with S3 (or Spaces) as the active connector the buffered batches live in the bucket under `p2p-relay/`, not on the web host's disk; otherwise they use `data/p2p-relay`. The local disk keeps a 64 MB free-space reserve.
  - Only available over HTTPS (or localhost) because it needs WebCrypto; the Settings > P2P Relay tab lets an admin turn it off or set how much encrypted data one share may buffer at once (default 1 GB). Relayed data counts toward the server's bandwidth.
  - New migration `016_add_p2p_relay_channels_table`, new routes under `/api/p2p/relay/...`, new `public/assets/p2p-transport.js`
  - Plan: [`plans/p2p-relay-fallback-plan.md`](plans/p2p-relay-fallback-plan.md) (replaces the TURN server plan)
- "Leave files for later" - a sender can leave the (browser-encrypted) files on the server so a recipient who is not online can download them within the next 2 hours, even after the sender has gone offline. The files stay on the server until the share has been idle for 2 hours or the sender deletes them; nothing is kept permanently. A recipient who opens the link uses them automatically, and it is the fallback for browsers that cannot store files (no IndexedDB, for example private browsing): they ask the sender to leave the files on the server. Settings > P2P Relay > size limit applies (files left for later cannot exceed it). New migrations `017_add_p2p_relay_drop_flag`, `018_add_p2p_relay_bytes_stored` and `019_add_p2p_relay_batches_table`, new routes `/api/p2p/relay/@type/@token/drop`.
- A collapsible "Connection details" log on the P2P share pages (sender and recipient) records connection attempts, relay requests and errors, so a stuck transfer can be diagnosed on a phone. Relay problems now stay on screen instead of being overwritten by the reconnect messages.
- Receiving files keeps working in browsers where IndexedDB is unavailable and the sender cannot leave files on the server: they are held in memory and lost when the page closes.

### Fixed
- When a phone locked during an upload and the browser reloaded the sender page, the page showed the session list and the upload only restarted after tapping the session. The sender page now reopens the session it was showing, and asks the browser to keep the screen on while a share is open.
- Sharing a file the sender's browser could not read (for example a large video) reported success while sending nothing, and the recipient looped reconnecting. Files are now read one megabyte at a time instead of loading the whole file into memory, an unreadable file is reported on both pages ("Could not read ...") and the recipient no longer reports success or reconnects after the sender finished with incomplete files.
- Sharing files to a phone on mobile data looped forever (connected, receiving, "waiting for resume", connecting again): a direct connection can open yet carry no data. The recipient now continues through the relay when nothing arrives or the direct connection drops twice, and the sender waits for a direct connection's send buffer to drain instead of reporting "All files sent" while the data was still queued. The status now says whether the connection is direct, via the relay, or from files stored on the server.
- The P2P pages could stay on "Connecting to sender..." forever: the recipient now goes through the relay when the PeerJS signaling server cannot be reached, and shows an error instead of hanging if the page fails to start.
- Browsers could keep running an old cached `p2p-*.js` after an upgrade, which broke the P2P pages: the scripts are now loaded with a version based on the file's modification time.

### Changed
- The dev stack is now driven by `./dev` (`./dev up`, `down`, `logs`, `deploy`), compatible with LanProjectsControlPanel (lpcp). Ports are now published on 127.0.0.1 only (previously every address): `./dev up --bind=IP` publishes them on one address so several projects can run side by side, `./dev up --host=NAME` serves HTTPS under that name (replaces `DEV_HOSTS` for the run), and `./dev up --lan` publishes them on every address, which phones and tablets on the network need. `./dev launch` and `./dev config.launchers` give lpcp an "Open in the browser" button. `./dev config.logs` lists the container logs and the `data/logs/` files (application, Apache error and access) for lpcp's log viewer. `deploy.sh` is replaced by `./dev deploy [user@host] [path]` (same behavior).
- The dev Caddy proxy is now the front door on port 80 as well as 443: it serves the same routes (app, S3 bucket, `/dev-ca.crt`) on plain HTTP, and the app container no longer publishes a port of its own. This makes `http://localhost` work with S3 uploads and lets lpcp's proxy (`https://phuppi.localhost`) reach the bucket, so register the project with lpcp as `./dev add phuppi <path> --up './dev up --bind={bind} --host={host}'`. Caddy no longer redirects named hosts from HTTP to HTTPS. Garage's S3 port (3900) stays on loopback unless `--bind` is another 127.x address. Restart Caddy (`./dev down && ./dev up`) after pulling.
- P2P share and receive sessions now expire 2 hours after their last activity instead of 7 days after creation. Any activity (PIN check, an open sender page, transfers, downloads) extends them. Expired sessions, their stored files and their connection history are cleaned up automatically as requests come in (no cron needed).
- The P2P PIN verification of a share is now also remembered server-side (the relay trusts that, not the browser cookie)

## [2.8.0] - 2026-11-04
### Added
- Share to Phuppi from Android - Phuppi is now an installable web app (`public/manifest.webmanifest`, `public/sw.js`) and appears in the share sheet for photos, videos and files once it has been added to the home screen in Chrome. Shared files are kept in the browser, then uploaded to the account on the new `/share-target/receive` page (local and S3 storage, with per-file progress and retry for failures). Visitors who are not logged in are sent to log in first and returned to that page, with the shared files kept in the meantime.
  - Works in Chrome for Android on a site with a valid HTTPS certificate and a public domain name (confirmed on production). Not available in Firefox or on iOS Safari, which do not support web share targets; the planned mobile app covers those.
  - New routes `GET /share-target/receive` and `POST /share-target` (fallback when no service worker is active), `ShareTargetController`
  - Dev stack: a Caddy service now serves the app and the dev S3 bucket over HTTPS on port 443 from one address, with certificates from its own local CA (no files to generate). Set `DEV_HOSTS` (for example `localhost, 192.168.1.20`) and `DEV_DEFAULT_HOST` (the LAN IP) in `.env` so phones on the local network can use it, rebuild with `docker compose up -d --build`, and install the CA from `https://<host>/dev-ca.crt` on the phone.
  - Optional `public_endpoint` on S3 connectors: the address browsers use in presigned URLs when it differs from the address this server connects to. Every S3 connector pointing at the dev Garage sets it from the new `S3_DEV_PUBLIC_ENDPOINT` (default `request`: the HTTPS origin the browser used), so browser uploads to Garage no longer need a `garage` hosts entry when using the HTTPS address.
  - Plan and issue: [`plans/mobile-app-share-integration-plan.md`](plans/mobile-app-share-integration-plan.md), [`plans/mobile-app-share-integration-issue.md`](plans/mobile-app-share-integration-issue.md)

### Changed
- Files: the search field, sort order and rows-per-page dropdowns now sit together in a bar on the left, with the blue Upload Files button at its right end, matching the notes page. This replaces the three-dot options button. On phones the bar stacks into one column with its contents aligned right.
- Files: the Select All and "With n Selected" menu is hidden until something is selected, then floats at the top of the screen while scrolling as before.
- Files: each card has a checkbox button at the end of its footer, next to Share, to select or deselect it (shift+click selects a range, as clicking the card does).
- Notes: the Edit and Share buttons on each card are attached to each other, like Download and Share on the files page.
- Notes: the search field is on the left of the list bar, with the sort order and rows-per-page choices next to it.
- Notes: the blue Create New Note button sits at the right end of the search bar. On phones, where the bar stacks into one column, its contents are aligned to the right.
- Notes: the pagination moved below the list and floats at the bottom of the screen while scrolling, as on the files page.
- Notes: the View button is gone. Click or tap a note's preview text to open it. Selecting text in the preview (drag, long press or double click) still works for copying and does not open the note.
- Settings → Preview Settings → Preview Management: an "Only regenerate these file extensions" checkbox enables a comma separated list (for example `jpg, png, pdf`) that restricts both "Regenerate All Previews" and "Regenerate Failed Previews" to files with those extensions, so video previews are not redone needlessly. Unticked, every file is included as before. The settings endpoint accepts an optional `extensions` field for the two regenerate actions.

### Fixed
- Notes and Files: with several pages of results the pagination bar was wider than a phone screen, which made the whole page scroll sideways and pushed dialogs off the edge. The bar now stays within the screen and scrolls inside itself.
- Notes: with a long note name, the close icon in the view and share dialogs dropped under the title; it now stays at the top right.
- Notes: the note view dialog now fits inside the screen on phones (it was off-center and clipped), laid out like the file preview dialog: a close icon in the header, the text scrolling inside, and View Raw and Copy below.
- Notes: long preview text with no spaces (a URL, for example) no longer spills outside its card; it wraps.
- Photo thumbnails now honor the EXIF orientation tag, so pictures taken in portrait are no longer shown sideways in the file list. Existing thumbnails are not changed; regenerate them to correct old photos.
- Image thumbnails keep the photo's proportions. They were stretched to the configured width and height; that size is now a maximum the thumbnail fits inside, and small images are no longer enlarged. Regenerate existing previews to apply it.
- File type icons, default avatars and the docs pages were not found on installs laid out as `src/` and `public/` (as `deploy.sh` produces): the web root defaulted to `html/`, which only existed in the Docker image. It now defaults to `public/`, and `PHUPPI_PUBLIC_PATH` still overrides it. The Docker dev and e2e stacks now mount `public/` at `/var/www/public` (Apache's document root moved with it); run `docker compose up -d --build` after pulling.
- Preview and file redirects to S3 presigned URLs now use a temporary (302) redirect instead of a permanent (301) one, so browsers no longer cache an expired or unreachable storage address for a file.

## [2.7.0] - 2026-11-01
### Added
- Reverse P2P file receiving - a logged-in user creates a receive session and shares its URL or QR code; a guest (no account needed) opens the page, enters the PIN, picks files on their device and sends them straight to the owner over WebRTC. Files never touch the Phuppi server.
  - "Receive Files" link in the main navigation for logged-in users
  - 2-digit PIN to protect against man-in-the-middle; the receiver's peer ID is hidden until the PIN is verified, and the PIN locks after repeated wrong attempts
  - Received files can be downloaded individually or as one zip
  - Database migration 015 (`src/migrations/015_add_p2p_receive_sessions_table.php`) adds the `p2p_receive_sessions` table
  - [`P2PReceiveSession`](src/Phuppi/P2PReceiveSession.php) model and `P2PController` actions; routes under `/p2p/receive/...` and `/api/p2p/receive/...`
  - Plan and issue: [`plans/reverse-p2p-file-receiving-plan.md`](plans/reverse-p2p-file-receiving-plan.md), [`plans/reverse-p2p-file-receiving-issue.md`](plans/reverse-p2p-file-receiving-issue.md)
- Dry-run mode for storage migration - a "Dry run" checkbox on the Settings → Migration tab reports what would be migrated (missing source files, files already at the destination, transfer limit) without copying anything or recording transfer statistics. Preview and video-preview files are not included in the dry-run byte count.
- Shift+click range selection in the file list - after clicking a file's checkbox, shift+click another checkbox on the same page to select every file between them.
- End-to-end test suite (Playwright, dev-only, in `tests/e2e/`) running against an isolated Docker stack with a local PeerJS server. Covers P2P sharing, reverse P2P, navigation, zip downloads, file selection, migration dry run and S3 storage (uploads through presigned URLs, ranged downloads, zip) against a Garage container. See [`tests/e2e/README.md`](tests/e2e/README.md).

### Changed
- Development Docker stack: MinIO is replaced by [Garage](https://garagehq.deuxfleurs.fr/) (`dxflrs/garage:v2.4.1`) as the S3-compatible dev storage, because the `minio/minio` and `minio/mc` images were removed from Docker Hub. Setup is automatic through the `garage-init` service (`docker/garage/init.sh`).
  - Environment variables renamed from `MINIO_*` to `S3_DEV_*` (`S3_DEV_ENDPOINT`, `S3_DEV_ACCESS_KEY`, `S3_DEV_SECRET_KEY`, `S3_DEV_BUCKET`, `S3_DEV_PATH_PREFIX`). The access key must be `GK` + 24 hex characters and the secret 64 hex characters, so update your `.env` from `.env.example`.
  - The auto-created dev connector is now named `s3-dev` (was `minio-default`) and reads its endpoint from `S3_DEV_ENDPOINT` instead of a hard-coded address.
  - Browser uploads to the dev bucket need `127.0.0.1 garage` in your hosts file (see the README). The init script also sets CORS rules on the bucket.
- The file list's upload form is now hidden when the page loads. A blue "Upload Files" button at the top right slides it into view (and hides it again); the animation is skipped for users who prefer reduced motion.
- The file list search field moved out of the menu to the far left of the row with the "Upload Files" button, and it is shown to users who cannot upload too. On narrow screens the search field is full width, with a divider between it and the button.
- The main navigation is tidier: a plain menu bar replaces the row of blue buttons. Files, Notes, P2P Share and Receive Files stay on the bar, the current page is highlighted, and everything else moves into two menus: **Admin** (Settings, Users, Vouchers, shown according to permissions) and **Account** (Profile, Short Links, Log Out). On phones the bar collapses behind a "Menu" button. The Duplicates page is no longer in the main navigation; open it from the new "Duplicates" tab on the Settings page. Note that `/duplicates` is permitted by file permissions, so non-admin users who could use it before now need the direct URL.
- The file list is now a grid of cards: three across on desktop, two on tablets and one on phones. A card shows the preview thumbnail, file ID and name, notes, size, type and upload date, with Download and Share buttons in its footer. Click a card to select it (the selection is shown by a blue border and shadow instead of a checkbox) and shift+click another card to select every card in between. Click the thumbnail to open the preview. Cards can also be selected from the keyboard (Enter or Space).
- The file preview dialog now has a close icon at the top right of its header (like the share dialog) and shows the file ID, size and upload date under the file name. Its footer has Download and Share buttons in place of the Close button.
- Removed the per-row "Delete" button from the file list. Files are deleted with "Delete Selected" in the bulk actions menu (select one or more files first).
- The file list sort order and rows-per-page options moved out of the list menu into a three-dot "more options" menu next to the search field.
- The file list menu (Select All and bulk actions) stays pinned to the top of the screen while you scroll a long list, so its controls are always within reach.
- The file list pagination moved from above the list to below it, centered. It floats at the bottom of the screen while you scroll a long list, so you can always reach it, and rests under the last item at the end of the page.
- "Zip & Download" error handling - the whole download now fails with a JSON error listing the unreadable files instead of silently returning a partial or empty zip. The file list shows the failed file names and a "Building zip..." state.

- S3 storage no longer uses the bundled AWS SDK. A small built-in client ([`S3Service`](src/Phuppi/Storage/S3Service.php), AWS Signature V4 over PHP curl) now handles S3, Digital Ocean Spaces, MinIO and Garage. Existing connectors keep working unchanged; downloads stream on demand (including HTTP Range requests) without loading files into memory. **The PHP `curl` extension is required for S3 connectors** (PHP `SimpleXML` is used to read bucket listings).

### Removed
- The bundled AWS SDK (`src/aws/`, 394 files, about 6 MB). The install is that much smaller. `S3Storage::getS3Client()` is now `getClient()` and returns the `S3Service`.

### Fixed
- "Zip & Download" sent the zip file twice, wasting bandwidth; temporary files are now always cleaned up, including on error paths.
- "Zip & Download" returned plain text instead of JSON when no file IDs were given.
- Settings → Data Repair: the orphaned files scan no longer lists generated preview files (the `previews/` and `video-previews/` folders inside each user's folder), so they can't be imported or flagged by mistake.

## [2.6.1] - 2026-03-25
### Added
- Secure Storage Connector API Keys - AES-256-GCM encryption to protect S3/DO Spaces API keys
  - Master key system with two setup options: environment variable (`PHUPPI_STORAGE_KEY_MASTER_KEY`) or key file (`data/storage-key.key`)
  - Cryptographically secure 256-bit key generation via Settings UI
  - Automatic encryption of API keys when adding/updating storage connectors
  - On-the-fly decryption when connecting to storage services
  - Migration 014 (`src/migrations/014_encrypt_storage_keys.php`) adds encrypted key storage fields
  - [`EncryptionHelper`](src/Phuppi/Helper/EncryptionHelper.php) class with AES-256-GCM encryption/decryption using OpenSSL
  - Settings UI with "Secure Keys" tab for key generation, configuration status, and key file management
  - Security status indicators: green (secure mode active), yellow (no master key), red (S3/DO connectors without secure mode)
  - Documentation at [`public/docs/secure-storage-keys.md`](public/docs/secure-storage-keys.md)
  - For existing installations: automatic migration to encrypt existing plaintext keys when master key is configured

### Fixed
- Storage connector preview generation - fixed issue where preview generation failed after switching between storage connectors by using the correct connector for each file based on per-file storage connector tracking

## [2.6.0] - 2026-03-21
### Added
- P2P File Sharing via QR Code and Browser - new feature allowing direct file transfer between devices without uploading to the server
  - Select files from your device and share directly with another person via WebRTC P2P connection
  - QR code for easy connection establishment
  - 2-digit PIN for MITM (Man-in-the-Middle) protection
  - Sender creates share session with files, generates QR code and PIN
  - Recipient scans QR code, enters PIN, receives files directly over WebRTC
  - Uses PeerJS for WebRTC signaling
  - All dependencies downloaded and hosted locally (no CDNs)
  - Database migration: `p2p_shared_files` table for share tokens and metadata
  - Session management: view and manage active P2P sessions from the main P2P page
  - Multiple recipients per session: sender can share files with multiple recipients simultaneously
  - Connection tracking: database table `p2p_connections` tracks individual recipient connections with status (connected/disconnected/completed)
  - New API endpoints for session and connection management:
    - `GET /api/p2p` - List all active P2P sessions for current user
    - `GET /api/p2p/@token/connections` - Get all connections for a session (owner only)
    - `POST /api/p2p/@token/connections` - Register a new recipient connection
    - `DELETE /api/p2p/@token/connections/@id` - Mark connection as disconnected
  - [`P2PConnection`](src/Phuppi/P2PConnection.php) model with full CRUD operations and connection status tracking
  - TURN server support planning - future feature to enable P2P connections in restricted network environments (behind corporate firewalls, CGNAT, symmetric NAT). See [`plans/p2p-turn-server-plan.md`](plans/p2p-turn-server-plan.md) and [`plans/p2p-turn-server-issue.md`](plans/p2p-turn-server-issue.md) for technical specification.

### Fixed
- Re-transfer bug: fixed race condition that caused already-downloaded files to be re-transferred when recipient refreshed the page. Completed files now load before P2P connection initializes, and the system properly skips already-completed files during transfer.
- Resume-request optimization: filtered out already-completed files from resume requests to reduce unnecessary network traffic

## [2.5.1] - 2026-03-21
### Added
- Advanced options for file upload - collapsible section with textarea for entering file notes. Notes are saved to the database and visible only to the file owner.
- Per-file storage connector tracking - the system now records which storage connector (local, MinIO, S3, DO Spaces) was used when uploading each file. Preview generation now uses the correct connector for each file, fixing issues where preview generation failed after switching between storage connectors.
- "Regenerate Failed Previews" button in Preview Settings - allows requeuing files that failed to render previews for retry
- Skip unsupported file types from preview generation - audio files and other unsupported types are now automatically skipped during preview generation (marked as completed without attempting preview creation)

### Fixed
- Batch share modal file list now collapsible - on mobile devices with many selected files, the modal was unusable because the file list pushed the textarea and submit button off-screen. File list is now collapsed by default with toggle to show/hide, and has max-height with scroll.
- File notes are now private - notes are no longer displayed on batch shared pages. Notes were being exposed to anyone with the share link, but they should only be visible to the file owner.
- Notes list empty/500 error when importing notes from another server - added robust UTF-8 encoding detection and conversion in NoteController. Notes imported from databases with different character encoding (e.g., ISO-8859-1) now display correctly. Uses mb_check_encoding() to detect invalid UTF-8, then mb_convert_encoding() with ISO-8859-1 fallback, then iconv with //IGNORE as final fallback.

## [2.5.0] - 2026-03-21
### Added
- Batch share thumbnails in file list - users can now see preview thumbnails when accessing batch shares via valid token
- Preview modal for batch shares - clicking on a file thumbnail opens a modal showing image/video/PDF previews
- Video playback support in batch share modal - uses transcoded video preview if available, falls back to original video
- Token-based access fixes - resolved 403 errors when accessing previews via batch share tokens by skipping redundant permission checks in preview endpoints

### Changed
- Updated batch-share.latte to use Preact with htm-standalone for interactive file list with preview modal
- Modified FileController to pass file metadata as JSON to batch-share template
- Unified share endpoints: single file shares now reuse batch share view/functionality for consistent UX - both `/files/shared/@token` and `/files/batch/@token` now render the same batch-share.latte template

### Fixed
- Invalid share token error page now uses phuppi layout template - when accessing `/files/shared/{token}` with an invalid or expired token, users see a styled error page with the phuppi logo, navigation, and error message instead of a plain white screen with error message

## [2.2.3] - 2026-03-18
### Added
- Record file transfer statistics for all ingress/egress data from data storage connectors
- Display file transfer statistics on storage connector list: data in/out since Calendar Month started and past 7 days
- Async deletion of transfer stats when files are deleted - prevents orphaned records and improves performance for large tables
- [`deleteByFileId()`](src/Phuppi/Service/TransferStats.php) method in TransferStats service for batch deletion of stats by file ID
- [`DeleteTransferStatsJob`](src/Phuppi/Queue/DeleteTransferStatsJob.php) class and queue system for asynchronous processing
- Migration 009: `delete_transfer_stats_jobs` table for queue job management
- CLI queue worker now processes delete transfer stats jobs
- Error details modal for storage connector migration - when errors occur during migration, an info icon appears next to the error count. Clicking it shows a modal with file id, filename, filesize, and error message for each error encountered. The modal updates dynamically as errors occur.

### Fixed
- Database connection handling in TransferStats service - now uses `Flight::transferStatsDb()` consistently for all operations
- Transfer limit counting to include bytes transferred from source even when transfers fail - previously, when a transfer failed partway through, the bytes already read from source were not counted against the transfer limit, causing discrepancies between source egress stats and the displayed transfer limit usage.

## [2.2.2] - 2026-03-14
### Added
- Storage migration advanced features
- Transfer limit control (slider + text input, 0-100GB) for managing S3 free tier bandwidth
- Transfer priority options: smallest first, largest first, newest first, oldest first
- Real-time progress display showing transfer vs limit
- Auto-stop when transfer limit is reached
- Migration tool now skips existing files without counting toward limit

## [2.2.1] - 2026-03-12
### Added
- Digital Ocean Spaces support (S3-compatible cloud storage)
- Storage connector management UI
- Migration tool for moving files between storage connectors

## [2.1.0] - 2026-02-28
### Added
- Automatic preview thumbnails for images, videos, and documents
- Configurable background queue processing: CLI worker (`src/bin/queue-worker.php`) or AJAX for shared hosting
- PreviewGenerator service with image resizing, video frame extraction (FFmpeg), document rendering
- Database tables: `preview_jobs`, `queue_locks`; migration [`src/migrations/004_add_preview_fields.php`](src/migrations/004_add_preview_fields.php)
- Admin settings: queue mode, preview dimensions/quality/format, regenerate/clear all previews
- Tools: `src/bin/regenerate-previews.php`
- UI updates: preview display/status in filelist, AJAX queue trigger
- Docker support: FFmpeg, Imagick, Poppler

### Changed
- Updated README.md and plans/preview-image-generation.md
- Enhanced FileController, SettingsController, Storage integration

## [2.0.0] - 2026-02-XX
### Added
- Batch file sharing
- URL shortener with expiration
- User password change
- SQLite WAL mode and concurrency improvements
- Large file download fixes

## [1.0.4] - YYYY-MM-DD
### Added
- Create sharable link (screenshot v1.0.4)

## [1.0.3] - YYYY-MM-DD
### Added
- Voucher management (screenshot v1.0.3)

[Full commit history](https://github.com/AntzCode/phuppi/commits/main)

Author: Anthony Gallon, Owner/Licensor: AntzCode Ltd <https://www.antzcode.com>, Contact: https://github.com/AntzCode
