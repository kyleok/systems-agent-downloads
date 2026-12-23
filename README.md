# Systems agent downloads

This is the public distribution location for the generic Linux Systems telemetry agent. Downloads do not require a GitHub account. This repository does not contain site settings, a registration server, credentials, or private history.

1. Download the archive, manifest, manifest signature, verifier, release public key, and Sigstore bundle from a single release.
2. With [Cosign](https://docs.sigstore.dev/cosign/system_config/installation/), verify the release public key without a GitHub token:

```sh
cosign verify-blob --bundle release-public.sigstore.json \
  --certificate-identity https://github.com/kyleok/systems-agent-downloads/.github/workflows/publish.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com release-public.pem
openssl dgst -sha256 -verify release-public.pem -signature manifest.sig manifest.json
sha256sum verify_install.py
```

Only run the verifier if the last checksum equals the verifier digest in the now verified manifest. Use an explicit release version and a new output directory:

```sh
python3 verify_install.py --source . --public-key release-public.pem --version v0.1.0 --install-dir ./systems-agent
```

Registration is separate. The owner verifies the device through the approved private operator channel. Do not send passwords, tokens or hardware identifiers to this public repository. After receiving an approved profile and its trusted CA through the operator channel, use the signed Linux activation tool with a system-installed, verified Telegraf package. It defaults to validation only:

```sh
sudo python3 ./systems-agent/activate_linux.py --approval ./approved-device --ca /path/to/approved-ca.crt --org homelab --apply
```

Do not enable another agent on an already collecting machine; use the operator's handover and verify data arrival.
