# START HERE — C6 BILLIONMAIL RUNTIME

**Service:** C6-managed self-hosted mail-server and newsletter runtime  
**Repository:** `HloniHypnotiseMe/BillionMail`  
**Branch:** `dev` (verify current default branch before work)  
**Last reviewed:** 2026-12-08  
**Evidence basis:** C6-Os repository registry and current README on `dev`. Upstream provenance, local C6 modifications, production pin and runtime must be verified before changes.

> This repository is a mail-server runtime component, not the canonical C6 transactional mail API. Read this file before changing mail-server source, deployment, SMTP/IMAP, DNS, campaign sending or data retention.

## 1. Product and service boundary

The C6 repository registry describes BillionMail as a self-hosted mail-server runtime with Postfix, Dovecot, Rspamd, Roundcube, SMTP submission, IMAP/POP3 and mail administration. Its upstream README describes mail-server and email-marketing/newsletter capabilities.

C6 Mail Services remains the central transactional mail/event API for C6 applications. Do not replace or bypass that API by connecting product frontends directly to the mail-server runtime.

## 2. Read in this order

1. This file.
2. `README.md` and the repository's licence/provenance notices.
3. Current Compose files, environment templates and installation scripts.
4. C6-specific deployment overlays, patches and configuration.
5. DNS, TLS, SMTP, IMAP, spam-control, queue, storage and backup configuration.
6. C6 Mail Services integration contract and C6-Os security/evidence policies.

## 3. Upstream and C6 ownership boundary

Before editing, establish:
- whether this repository is a fork or maintained copy of upstream BillionMail;
- exact upstream commit/tag and C6-specific patch set;
- licence obligations and notices;
- which files are C6 deployment configuration versus upstream application source;
- how updates are reviewed and safely reconciled.

Do not replace the repository wholesale with upstream or overwrite C6 deployment changes. Preserve provenance and licence notices.

## 4. Security and operations

- Never commit mail credentials, DKIM private keys, TLS private keys, API tokens or mailbox secrets.
- Protect mailbox data, subscriber lists, campaign content and delivery logs.
- Verify SPF, DKIM, DMARC, reverse DNS, TLS, abuse controls, rate limits, bounce/complaint handling and unsubscribe/consent behavior before sending campaigns.
- Keep the mail-server runtime behind the approved network and access boundary.
- Do not claim delivery, inbox placement, sending capacity or compliance from a running container or upstream feature list.
- Inspect current branch, HEAD, working tree, images, volumes and backups before editing.
- No DNS changes, production mail changes, restarts, migrations or deployments without explicit approval.

## 5. Verification requirements

Verify the pinned image/source, deployment topology, persistent volumes, SMTP/IMAP reachability, authentication, TLS, queue behavior, delivery/bounce evidence, abuse controls, backup and restore. Test transactional mail through C6 Mail Services separately from newsletter/campaign sending.

## 6. Current state

- **EXISTS:** repository and upstream BillionMail feature documentation.
- **WORKS:** not established by README alone.
- **VERIFIED:** C6 production pin and runtime require direct verification.
- **LIVE:** not claimed here.
- **NEXT:** establish provenance/pin, inspect C6 overlays, verify current deployment and mail-domain configuration, and document the tested integration boundary with C6 Mail Services.
