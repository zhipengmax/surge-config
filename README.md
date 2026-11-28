# Surge 6 Personal Configuration

A sanitized, public Surge 6 configuration derived from [ClashConnectRules/Surge](https://github.com/ClashConnectRules/Surge/blob/main/Surge.conf).

## Hosted profile

- Raw profile URL: https://raw.githubusercontent.com/zhipengmax/surge-config/main/Surge.conf
- Repository: https://github.com/zhipengmax/surge-config

## Privacy and security

This repository is public. It intentionally contains **no airport subscription URL, token, password, or private proxy node**.

The public template:
- Preserves the upstream policy groups, routing rules, DNS/host mappings, URL rewrites, and header rewrites.
- Removes wildcard HTTP/SOCKS listeners and public remote-controller/API endpoints.
- Disables hotspot access and restricts proxy access to LAN.
- Removes `skip-server-cert-verify = true`; certificate validation remains enabled.
- Leaves `[Proxy]` empty and configures `AllServer` to include locally supplied proxies.

## Add your private subscription in Surge

Do not paste a subscription URL into this public repository.

1. Add this hosted profile in Surge 6 using the Raw profile URL above.
2. Keep the public profile linked to receive updates. When Surge offers a local/linked layer for editing a read-only section, create that local layer.
3. In the local layer, override the `AllServer` policy group with your provider's private subscription URL. Use this form, replacing the example URL only inside Surge on your device:

   ```ini
   AllServer = select, policy-path="https://YOUR_PRIVATE_SUBSCRIPTION_URL", update-interval=86400, no-alert=0, hidden=0, include-all-proxies=0, policy-regex-filter=^((?!Remain|Expired|官网|如需|套餐|去除|剩余|距离|Reset|重置|流量).)+$
   ```

4. Save and refresh the profile. Confirm that the imported proxy names appear under `AllServer`.

The exact menu wording can vary by Surge 6 build. If your Surge version does not offer a local/linked layer for the `[Proxy Group]` section, do not edit the public file to add credentials; ask for help setting up a separate private local profile instead.

## Notes

- This is a template until you add your private subscription locally.
- MITM hostnames are retained from the upstream profile, but the certificate-verification bypass was removed. Install and trust the Surge MITM CA only if you intentionally use MITM.
- Third-party rule-set URLs remain external dependencies and may change independently of this repository.
