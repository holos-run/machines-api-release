> [!NOTE]
> This repository is archived since 2026-12-23. It held the releases of the machines API.
> The Holos API replaces the machines API on the Holos platform. What was
> released stays available, and nothing here is maintained.

# machines-api-release

The public releases of machines-api, a Go service that answers a stock `fly`
CLI on a Kubernetes cluster, with each Machine a Substrate actor. Its source,
`holos-run/machines-api`, is private. Each release is built from a signed tag
of that repository, signed, and published here by this repository's one
workflow, [`.github/workflows/release.yaml`](.github/workflows/release.yaml).

| What | Where |
| --- | --- |
| Images | `ghcr.io/holos-run/machines-api:vX.Y.Z`, `ghcr.io/holos-run/machines-init:vX.Y.Z`, multi-arch (linux/amd64, linux/arm64), each signed with cosign |
| kubectl plugin | `kubectl-machines_vX.Y.Z_<os>_<arch>.tar.gz` for linux and darwin on amd64 and arm64, attached to each [release](https://github.com/holos-run/machines-api-release/releases) |
| CRDs | `machines-api-crds-vX.Y.Z.yaml`, the Release and Machine CustomResourceDefinitions, group `machines.holos.run`, attached to each release |
| `checksums`, `checksums.asc` | the sha256 of every archive and of the CRDs, and its signature by the Holos project co-signing key |
| `digests`, `digests.asc` | each image as `ghcr.io/holos-run/<name>@sha256:<digest>`, and its signature by the Holos project co-signing key |

## Where trust comes from

Every check below ends at keys the owner, Jeff McCune, makes and controls,
committed in [`signing-keys/`](signing-keys). Nothing depends on GitHub
attestations or on Sigstore's public-good services: cosign signs with a key
of its own, uploads nothing to the Rekor transparency log and asks Fulcio for
no certificate.

| File | What it is |
| --- | --- |
| `signing-keys/maintainers/7716CCA9F8F7BE25.asc` | the owner's personal OpenPGP key, fingerprint `6BEC F977 6F93 E9F8 7BE9  A2B8 7716 CCA9 F8F7 BE25`. It signs each release tag in holos-run/machines-api. |
| `signing-keys/maintainers/9367030A05E132E6.asc` | the owner's OpenPGP key, fingerprint `92D9 88D1 D482 0C4C ABF1  45E9 9367 030A 05E1 32E6`, which certifies the co-signing key. |
| `signing-keys/cosigning.asc` | the Holos project co-signing key, an OpenPGP key that signs `checksums` and `digests` of every release, with its certification by 9367030A05E132E6. |
| `signing-keys/cosigning.fpr` | the co-signing key's fingerprint, which the workflow holds its secret key to. |
| `signing-keys/cosign.pub` | the cosign public key the images are verified with. |
| `signing-keys/cosign.pub.asc` | the co-signing key's signature of `cosign.pub`. |

So a person who trusts 9367030A05E132E6, by its fingerprint above, checked
out of band, can check the co-signing key, through it every asset and the
digests of the images, and through `cosign.pub.asc` the cosign key that signs
the images themselves.

What a signature says, and what it does not: the release tag was signed by a
maintainer, and the files and images are what this repository's Release
workflow built from that tag and published. The build itself is trusted:
it runs holos-run/machines-api's own `cmd/release`, Makefile, Dockerfile and
Go dependencies at the tag, on a GitHub-hosted runner, and the signatures
vouch for its output, not for a reproducible build or for those
dependencies. The workflow keeps that code away from the keys: it runs on
one machine, with no signing key, no registry login and a token that can
only read this repository, and the signing runs on another machine that
never runs any of it.

## Install kubectl-machines

```sh
v=vX.Y.Z
os=linux arch=amd64   # or darwin, arm64
mkdir "machines-api-$v" && cd "machines-api-$v"
gh release download "$v" -R holos-run/machines-api-release \
  -p "kubectl-machines_${v}_${os}_${arch}.tar.gz" -p checksums -p checksums.asc
# Verify, below, then:
tar -xzf "kubectl-machines_${v}_${os}_${arch}.tar.gz" kubectl-machines
install -m 0755 kubectl-machines ~/.local/bin/   # anywhere on PATH
```

Without `gh`, `curl -fsSLO` each file from
`https://github.com/holos-run/machines-api-release/releases/download/$v/`.

## Verify

Once, import the owner's key and the co-signing key, and check the
certification:

```sh
git clone https://github.com/holos-run/machines-api-release
cd machines-api-release
gpg --import signing-keys/maintainers/9367030A05E132E6.asc
gpg --fingerprint 9367030A05E132E6    # must be 92D9 88D1 D482 0C4C ABF1  45E9 9367 030A 05E1 32E6
gpg --import signing-keys/cosigning.asc
gpg --check-signatures "$(cat signing-keys/cosigning.fpr)"
```

The last command must list a `sig!` line by `9367030A05E132E6` on the
co-signing key's user ID: the owner's good certification. To have gpg show
the co-signing key's signatures as fully valid, rather than of unknown
validity, certify it yourself with
`gpg --quick-lsign-key "$(cat signing-keys/cosigning.fpr)"`, or mark
9367030A05E132E6 as trusted with `gpg --edit-key 9367030A05E132E6 trust`.

Then, for a release, in the directory the assets are in:

```sh
gpg --verify checksums.asc checksums
sha256sum -c checksums --ignore-missing
```

`gpg --verify` must report a good signature from the Holos project
co-signing key, with its fingerprint as in `signing-keys/cosigning.fpr`, and
`sha256sum` must report each file you downloaded `OK`. On macOS, use
`shasum -a 256 -c checksums --ignore-missing`.

For the images, check the digests and the cosign key, then each image:

```sh
gh release download "$v" -R holos-run/machines-api-release -p digests -p digests.asc
gpg --verify digests.asc digests
gpg --verify signing-keys/cosign.pub.asc signing-keys/cosign.pub
cat digests
cosign verify --key signing-keys/cosign.pub --insecure-ignore-tlog=true \
  ghcr.io/holos-run/machines-api@sha256:...
cosign verify --key signing-keys/cosign.pub --insecure-ignore-tlog=true \
  ghcr.io/holos-run/machines-init@sha256:...
```

with the digests `digests` names. `--insecure-ignore-tlog=true` is needed
because no signature is in a transparency log: the cosign key, which the
co-signing key vouches for, is the whole of the trust. Pull and deploy the
images by those digests, not by tag.

Releases up to v0.23.0 were made in holos-run/machines-api with lightweight
tags and GitHub attestations, before it became private; this repository
holds none of them.

## Release

A release is a signed tag in holos-run/machines-api and a dispatch here.
Only a maintainer with write access to both repositories makes one.

1. In a clone of holos-run/machines-api, tag a commit of main with an
   annotated tag signed by a key in
   [`signing-keys/maintainers/`](signing-keys/maintainers), and push it:

   ```sh
   git fetch origin
   git tag -s vX.Y.Z -m vX.Y.Z origin/main
   git push origin vX.Y.Z
   ```

2. Dispatch the Release workflow, from main:

   ```sh
   gh workflow run release.yaml -R holos-run/machines-api-release -f version=vX.Y.Z
   gh run watch -R holos-run/machines-api-release
   ```

The workflow has two jobs, on two machines.

**build**, in the `build` environment, which holds only the read-only deploy
key, with a token that can only read this repository and no registry login:

1. checks holos-run/machines-api out at the tag, and, in a step of its own
   before any code of that checkout runs, refuses a tag that is lightweight,
   names another commit or version, is not on main, or is not signed by a
   key in `signing-keys/maintainers/`;
2. runs the checkout's `cmd/release`, which checks the tag again, refuses
   CRDs that are not what `make generate` writes, and builds both images as
   OCI image layouts, the four archives and the CRDs asset. It pushes
   nothing and calls no GitHub API. Its output is kept in a file the job
   never prints, since these logs are public and the source is not; on a
   failure only the program's error is shown;
3. uploads them as the workflow artifact `release`, kept for one day.
   Anyone who can read this repository can download a run's artifacts, so a
   failed run's build is public for that day.

**publish**, in the `release` environment, which holds only the signing
secrets, with write access to this repository's contents and to the
packages. It never checks out holos-run/machines-api and runs none of its
code: only the workflow's own scripts, gpg, and crane and cosign at pinned
versions checked against their sha256.

1. checks the signing secrets against the public keys here: the co-signing
   key must be the one `cosigning.fpr` names, open with its passphrase and
   verify with `cosigning.asc`, which must carry a maintainer's
   certification; `cosign.pub.asc` must be its signature of `cosign.pub`;
   and the cosign key must be the private half of `cosign.pub`;
2. refuses a version this repository already has a tag, a release or a
   draft for;
3. accepts from the artifact only the file names a release has, as plain
   files; checks each OCI layout holds one image index for linux/amd64 and
   linux/arm64 whose blob has the digest its `index.json` names; and
   computes `checksums` itself;
4. pushes each layout with crane, checks the push and the registry's answer
   for the version tag are that digest, writes `digests` from it, signs
   `checksums` and `digests` with the co-signing key and each image digest
   with cosign, and verifies every signature with the keys here;
5. creates a draft release, uploads every asset to it by its id, downloads
   each back and compares it byte for byte with what was signed, checks the
   draft holds nothing else, and publishes it, which makes the tag `vX.Y.Z`
   here on the dispatched commit.

Publishing is the last step, so a failed run leaves at most a draft, never a
published, unsigned release. Delete such a draft
(`gh release delete vX.Y.Z -R holos-run/machines-api-release`), fix the
cause and dispatch the same version again; it overwrites the image tags the
failed run pushed, which no release named. Never move or reuse a release tag
in either repository.

This workflow runs only on `workflow_dispatch`, from main. There is no pull
request trigger: the repository is public, and code from a pull request must
never run with the deploy key, the signing keys or a token that can publish.
A change to the workflow or to `signing-keys/` is a reviewed pull request to
main; the ruleset below requires one.

## One-time setup

Made once by the owner, on a machine that holds 9367030A05E132E6. Steps 1
and 2 make secret keys: work in a directory outside any repository, keep the
secret keys and their passphrases offline, and delete the working copies
when the secrets are stored. Steps 4 to 9 need an organization owner.

1. **The Holos project co-signing key.** Make it, certify it with your key,
   and export the public key, the fingerprint and the secret key. gpg asks
   for a passphrase for the new key; choose a long random one.

   ```sh
   gpg --quick-gen-key "Holos Project (Co-Signing Key) <co-signing-key@holos.run>" ed25519 sign never
   FPR="$(gpg --with-colons --list-keys "co-signing-key@holos.run" | awk -F: '$1=="fpr"{print $10; exit}')"
   gpg --local-user 9367030A05E132E6 --quick-sign-key "$FPR"
   gpg --armor --export-options export-clean --export "$FPR" > cosigning.asc
   echo "$FPR" > cosigning.fpr
   gpg --armor --export-secret-keys "$FPR" > cosigning.secret.asc
   ```

   Replace `EMAIL` with the address the project answers at. Keep the
   revocation certificate gpg wrote to
   `~/.gnupg/openpgp-revocs.d/$FPR.rev` offline too. Do not export
   `cosigning.asc` with `export-minimal`: that drops the certification.

2. **The cosign key.** Make the pair, with a long random password, and sign
   the public key with the co-signing key:

   ```sh
   cosign generate-key-pair
   gpg --local-user "$FPR" --armor --detach-sign --output cosign.pub.asc cosign.pub
   ```

   writes cosign.key and cosign.pub; asks for COSIGN_PASSWORD

3. **Commit the public keys** to this repository, through a reviewed pull
   request, replacing the placeholders: `cosigning.asc`, `cosigning.fpr`,
   `cosign.pub` and `cosign.pub.asc`, into `signing-keys/`. Never commit
   `cosign.key` or `cosigning.secret.asc`. The publish job refuses to run
   while any placeholder is left.

4. **Environments.** Create `build` and `release`, each deployable from
   main only:

   ```sh
   R=holos-run/machines-api-release
   for env in build release; do
     gh api -X PUT "repos/$R/environments/$env" \
       -F 'deployment_branch_policy[protected_branches]=false' \
       -F 'deployment_branch_policy[custom_branch_policies]=true'
     gh api -X POST "repos/$R/environments/$env/deployment-branch-policies" \
       -f name=main -f type=branch
   done
   ```

   A required reviewer on `release` (Settings, Environments, release) is
   optional. With one, each publish waits for a person's approval, which
   stops a run nobody meant but also stops a release an agent runs
   unattended; without one, anyone who can push to main can publish.

5. **Secrets.** `build` holds only the deploy key that reads
   holos-run/machines-api, read-only, for this use only:

   ```sh
   ssh-keygen -t ed25519 -N '' -C machines-api-release -f machines-api-deploy-key
   gh api repos/holos-run/machines-api/keys -f title=machines-api-release \
     -f key="$(cat machines-api-deploy-key.pub)" -F read_only=true
   gh secret set MACHINES_API_DEPLOY_KEY --env build -R "$R" < machines-api-deploy-key
   rm machines-api-deploy-key machines-api-deploy-key.pub
   ```

   `release` holds only the signing secrets:

   ```sh
   gh secret set HOLOS_COSIGNING_GPG_KEY --env release -R "$R" < cosigning.secret.asc
   gh secret set HOLOS_COSIGNING_GPG_PASSPHRASE --env release -R "$R"   # paste the passphrase
   gh secret set COSIGN_KEY --env release -R "$R" < cosign.key
   gh secret set COSIGN_PASSWORD --env release -R "$R"                  # paste the password
   ```

   Then delete `cosign.key` and `cosigning.secret.asc` from the working
   directory, once they are kept offline. Set no repository-level secrets.

6. **Package access.** The images and their cosign signatures are pushed
   with the job's `GITHUB_TOKEN`, which writes to a package only when the
   package grants this repository access. For each of `machines-api` and
   `machines-init` under <https://github.com/orgs/holos-run/packages>:
   Package settings, Manage Actions access, Add repository,
   `machines-api-release`, role **Write**. If the package inherits access
   from holos-run/machines-api, turn off "Inherit access from source
   repository" first. Keep both packages public.

7. **Rulesets.** On main: no deletion, no force push, and a pull request
   before every change, so the workflow and `signing-keys/` change only by
   review. On the release tags: no update and no deletion. Creating a tag
   stays open to the workflow, which publishing the release uses.

   ```sh
   gh api -X POST "repos/$R/rulesets" --input - <<'EOF'
   {"name": "main", "target": "branch", "enforcement": "active",
    "conditions": {"ref_name": {"include": ["~DEFAULT_BRANCH"], "exclude": []}},
    "rules": [{"type": "deletion"}, {"type": "non_fast_forward"},
      {"type": "pull_request", "parameters": {
        "required_approving_review_count": 0, "dismiss_stale_reviews_on_push": true,
        "require_code_owner_review": false, "require_last_push_approval": false,
        "required_review_thread_resolution": false}}]}
   EOF
   gh api -X POST "repos/$R/rulesets" --input - <<'EOF'
   {"name": "release tags", "target": "tag", "enforcement": "active",
    "conditions": {"ref_name": {"include": ["refs/tags/v*"], "exclude": []}},
    "rules": [{"type": "update"}, {"type": "deletion"}]}
   EOF
   ```

   Raise `required_approving_review_count` once there is a second
   maintainer. There is no required status check: no workflow here runs on
   a pull request.

8. **Immutable releases.** In Settings, General, Releases, turn on release
   immutability (or `gh api -X PUT "repos/$R/immutable-releases"`), so a
   published release's assets and tag never change. The workflow fills a
   draft and publishes it last, which immutability allows. GitHub also
   records its own attestation of each immutable release; nothing here
   relies on it.

9. **Actions.** In Settings, Actions, General, keep the workflow
   permissions read-only by default (the workflow asks for what it needs)
   and leave "Allow GitHub Actions to create and approve pull requests" off.

To add or retire a maintainer, commit the ASCII-armored public key to
`signing-keys/maintainers/` as `<key ID>.asc`
(`gpg --armor --export-options export-minimal --export <key ID>`), or remove
it, through a reviewed pull request. To replace the co-signing key or the
cosign key, repeat step 1 or 2, then 3 and 5.

## License

The source of machines-api and this repository are licensed under the
Apache License, Version 2.0; see [LICENSE](LICENSE).
