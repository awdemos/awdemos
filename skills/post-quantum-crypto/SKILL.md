---
name: post-quantum-crypto
description: Strongest-cipher defaults and PQ SSH/crypto recipes.
version: 0.1.0
author: Andrew White (awdemos), Hermes Agent
license: MIT
platforms: [linux]
metadata:
  hermes:
    tags: [security, cryptography, ssh, post-quantum]
    related_skills: []
---

# Post-Quantum Crypto Skill

Standing rules and verified recipes for post-quantum cryptography as of
December 2026: PQ SSH signing keys (OpenSSH ML-DSA hybrid), PQ key
exchange, and the GitHub-side support needed to make them verifiable.
Facts below were checked against release notes and source repos; each
entry carries its verification anchor.

## When to Use

- Generating or rotating SSH keys (auth, signing, CA) on any host.
- Configuring git commit/tag signing with SSH keys.
- Reviewing TLS/SSH/crypto config for PQ posture.
- Any task where a cipher, KEM, or signature scheme must be chosen.

Don't use for: algorithm implementation details (FIPS 203/204/205
internals) or non-SSH PQ workloads (TLS 1.3 cipher suites are covered
by the standing rule, not by recipes here).

## Standing Rules (binding, December 2026)

- Always use the strongest cipher/scheme available unless Andrew
  explicitly asks for an exception. Default to hybrid PQ everywhere:
  ML-DSA-44+Ed25519 for SSH signatures, ML-KEM hybrid KEX for SSH
  transport. Record the exception and its reason when one is granted.
- Verify tool support before promising PQ: the signing/verifying stack
  (ssh-keygen, ssh_data, git) must each support the scheme, not just
  the generator.
- Pin provenance: build crypto tooling from released tarballs and check
  the published SHA256 (OpenSSH release notes list them in base64).

## Verified Facts (December 2026)

| Fact | Anchor |
|---|---|
| OpenSSH 10.4 (2026-07-06) added experimental composite `ssh-mldsa44-ed25519` (ML-DSA-44 + Ed25519, draft-miller-sshm-mldsa44-ed25519-composite-sigs), `ssh-keygen -t mldsa44-ed25519`, off by default | openssh.com/txt/release-10.4 |
| OpenSSH 10.6 (2026-10-06) enabled the hybrid algorithm by default, dropped the `@openssh.com` suffix; keys made with the 10.4 experimental build are NOT compatible and must be regenerated | openssh.com/txt/release-10.6 |
| OpenSSH 10.1 removed experimental XMSS support; added client `WarnWeakCrypto` for non-PQ key agreement; 10.6 added the server-side option | openssh.com/txt/release-10.1, release-10.6 |
| ML-DSA signing/verification requires OpenSSL 3.5+ (both OpenSSH and ssh_data state this) | release notes; github/ssh_data README |
| GitHub verifies SSH commit signatures with `github/ssh_data` (Ruby); ssh_data 2.1 (2026-12-03) supports ML-DSA-44/Ed25519: public keys, unencrypted OpenSSH private keys, certificates; sign/verify needs OpenSSL 3.5+ | github.com/github/ssh_data README + commit history |
| GitHub's key REGISTRATION endpoint rejects `ssh-mldsa44-ed25519`: its validator only accepts `ssh-(rsa\|dss\|ed25519)`, `ecdsa-sha2-nistp*`, and `sk-*@openssh.com`. ssh_data can verify PQ signatures, but you cannot upload a PQ key (tested 2026-12-22, HTTP 422 "Invalid property /key"). Strongest type GitHub accepts today: `ssh-ed25519` (verified badge confirmed via commits API, `verification.reason: valid`) | live API error + verified test commit |
| Fedora 44 ships OpenSSH 10.2p1: no PQ signature support (`ssh-keygen -t ml-dsa`/`mldsa44-ed25519` unknown); build 10.6p1 from source for keygen | `ssh -V`, binary strings, release notes |
| Git SSH signing: `gpg.format=ssh`, `user.signingKey`, optional `gpg.ssh.program` for a non-default ssh-keygen; needs git >= 2.34 | git docs / GitHub docs |
| PQ key exchange is live and needs no enabling: Fedora 44's 10.2p1 client and the 10.6 build both negotiate `mlkem768x25519-sha256` (hybrid ML-KEM-768+X25519) with github.com by default; all ML-KEM hybrids lead the default KexAlgorithms list, `WarnWeakCrypto` (on since 10.1) warns on any non-PQ fallback. Do not pin PQ-only: legacy hosts then hard-fail instead of warning-and-falling-back | live `ssh -v -T git@github.com` + `ssh -Q kex`, 2026-12-22 |

## Procedure: PQ SSH signing key

1. Build the toolchain once, persistent location (scratch dirs are
   pruned after 24h):

   ```bash
   cd "$(mktemp -d)" && curl -fsSLO https://cdn.openbsd.org/pub/OpenBSD/OpenSSH/portable/openssh-10.6p1.tar.gz
   echo 'qdyVZd/+hkD2TYY80poyvEo9vewFZqf8RMXW7nZ9Xzk=' | base64 -d > expect.bin
   openssl dgst -sha256 -binary openssh-10.6p1.tar.gz > got.bin && cmp expect.bin got.bin
   tar xzf openssh-10.6p1.tar.gz && cd openssh-10.6p1
   ./configure --prefix="$HOME/.local/opt/openssh-10.6" && make -j"$(nproc)" && make install
   ```

   Completion: `~/.local/opt/openssh-10.6/bin/ssh-keygen -V` prints 10.6.

2. Generate the key (no passphrase: GitHub's verifier handles
   unencrypted OpenSSH keys only):

   ```bash
   "$HOME/.local/opt/openssh-10.6/bin/ssh-keygen" -t mldsa44-ed25519 \
     -N '' -C "<purpose> <YYYY-MM>" -f "$HOME/.ssh/github_pq_sign"
   ```

   Completion: `.pub` exists and `ssh-keygen -lf <pub>.pub -E sha256`
   shows the composite type (`-Lf` is for certificates and will
   reject it).

3. Sign/verify self-test before involving git or GitHub. Two traps:
   `-Y sign` writes the signature to stdout (no `-o` flag exists in
   sign mode; a stray `-o` becomes a positional "file to sign"), and
   `-Y verify` takes the ALLOWED SIGNERS file via `-f` (`-r` is
   revocation-only). The allowed-signers line is
   `<identity> <keytype> <base64blob>` (authorized_keys shape):

   ```bash
   K="$HOME/.local/opt/openssh-10.6/bin/ssh-keygen"
   echo test | env -u SSH_AUTH_SOCK "$K" -Y sign -n git \
     -f "$HOME/.ssh/github_pq_sign" > /tmp/sig
   { echo -n "awdemos "; cat "$HOME/.ssh/github_pq_sign.pub"; } > /tmp/allowed
   echo test | env -u SSH_AUTH_SOCK "$K" -Y verify -n git -I awdemos \
     -s /tmp/sig -f /tmp/allowed
   ```

   `env -u SSH_AUTH_SOCK` is required when the running ssh-agent is
   older than 10.6: the agent refuses ML-DSA operations ("agent
   refused operation") instead of falling back to the key file.
   Completion: `Good "git" signature ... with MLDSA44-ED25519 key`.

4. Add to GitHub as a SIGNING key (needs `admin:ssh_signing_key`
   scope: `gh auth refresh -h github.com -s admin:ssh_signing_key`).
   GitHub currently rejects PQ key types at registration (see facts
   table): register an `ssh-ed25519` key for the Verified badge and
   keep the PQ key for the day the validator opens up.

   ```bash
   gh ssh-key add "$HOME/.ssh/github_ed25519_sign.pub" --type signing
   ```

5. Point git at it (per-repo or global). `gpg.ssh.allowedSignersFile`
   is required for `git verify-commit` (line format:
   `<email> <keytype> <base64blob>`):

   ```bash
   git config gpg.format ssh
   git config user.signingKey "$HOME/.ssh/github_pq_sign.pub"
   git config gpg.ssh.program "$HOME/.local/bin/git-ssh-sign"  # wrapper: unset SSH_AUTH_SOCK; exec 10.6 ssh-keygen
   git config gpg.ssh.allowedSignersFile "$HOME/.config/git/allowed_signers"
   git config commit.gpgsign true
   ```

6. Prove it end to end: make a test commit, push, confirm GitHub shows
   Verified (or `git verify-commit` locally for a green check).

## Pitfalls

- 10.4 vs 10.6: keys from the experimental `@openssh.com` era are
  rejected by 10.6. Regenerate, never convert.
- A passphrase-protected PQ key signs fine locally but GitHub cannot
  verify it (ssh_data handles unencrypted keys only). Keep the signing
  key unencrypted; protect the machine instead.
- ML-DSA keys are large (public key ~KB-scale): expect visibly bigger
  `authorized_keys`, known_hosts, and commit signature blobs. Normal.
- `gh ssh-key add` fails with HTTP 404 until the signing-key scope is
  refreshed; that is a scope error, not a bad key.
- Do not shadow the system `ssh-keygen` in `~/.local/bin` unless
  intentional; point `gpg.ssh.program` at the 10.6 binary instead.
- A pre-10.6 ssh-agent in `SSH_AUTH_SOCK` makes signing fail with
  "agent refused operation" (it does not fall back to the key file).
  Bypass with `env -u SSH_AUTH_SOCK`, or wrap in a small script that
  unsets it and execs the 10.6 `ssh-keygen`.
- Fedora/RHEL lag: distro OpenSSH (10.2-era) lacks PQ sigs. Check
  `ssh -V` before assuming, and rebuild rather than waiting.

## Verification

- [ ] Tarball SHA256 matched the published base64 digest
- [ ] `ssh-keygen -Lf` on the public key shows the composite PQ type
- [ ] `ssh-keygen -Y verify` round-trip passes locally
- [ ] Key appears on GitHub with type "signing"
- [ ] Test commit shows Verified on GitHub (or `git verify-commit` OK)