# cn-ip-rules

Mainland China IPv4 address ranges used by the TPVPN mobile apps to decide which
connections go direct (not through the VPN). This repository exists to publish the
adapted table openly, as required by its license.

- `cn_ipv4.txt` — one CIDR per line, sorted, 3,882 ranges. SHA-256 `0cb277c7c6a9f64f19bf567969f20a9975934397e39f14f4877fa857fb743e2a` (identify this table by its hash; TPVPN's internal rule-bundle version also covers other data and may change while this file does not).

## Source and license

This table is an **adaptation** of [chnroutes2](https://github.com/misakaio/chnroutes2)
by the misakaio/chnroutes2 project and its contributors, taken from upstream commit
`4887bd8a6629e2d81d9a37bcb661786d8a6095af`
(<https://raw.githubusercontent.com/misakaio/chnroutes2/4887bd8a6629e2d81d9a37bcb661786d8a6095af/chnroutes.txt>).

**Changes made:** ranges were de-duplicated, ranges contained in other ranges were
dropped, adjacent ranges were merged, and the result was re-sorted. No ranges were added.

The upstream work and this adapted table are licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
(The upstream README links CC BY-SA 2.0 while its LICENSE file is the 4.0 text; the
stricter 4.0 terms are followed.) The data is provided as-is, without warranties of
any kind.

## 说明

TPVPN 手机 App「智能模式」用这张大陆 IPv4 网段表决定哪些连接直连、不走 VPN。
本表改编自 chnroutes2（CC BY-SA 4.0），已修改：去重、去掉被包含的网段、合并相邻网段、重新排序，
没有新增网段。改编后的表同样按 CC BY-SA 4.0 授权，在此公开、不加密发布。
