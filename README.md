# Cubie A5E feed (Ongkur)

Signed opkg feeds for the Radxa Cubie A5E running ImmortalWrt 24.10 (kernel 6.6.83).

- Root of this repo: kmod feed (294 packages) — `src/gz ongkur_core https://i-am-ongkur.github.io/cubie-a5e-feed`
- `apps/`: LuCI apps feed — `src/gz ongkur_apps https://i-am-ongkur.github.io/cubie-a5e-feed/apps`
- `routing/`: mirror of the official ImmortalWrt 24.10.7 routing feed — `src/gz ongkur_routing https://i-am-ongkur.github.io/cubie-a5e-feed/routing`

Signing key fingerprint: 295daf5ae5f548c2 (public key file `295daf5ae5f548c2` in this repo;
on the router it belongs in /etc/opkg/keys/).
