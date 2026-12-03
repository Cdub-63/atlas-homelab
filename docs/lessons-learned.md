# Lessons learned

## Invisible LUKS passphrase prompt at boot
**Problem:** The screen stayed blank at the unlock prompt, so I could not see where to type the passphrase.
**Cause:** PureBoot hands off no framebuffer Linux can use, and the i915 graphics driver was not in the initramfs, so video only came up after unlock.
**Fix:** Added i915 to `/etc/initramfs-tools/modules` and rebuilt the initramfs. I kept a backup initrd and a GRUB fallback entry until the new one was verified.

## Docker bypasses ufw
**Problem:** A container port could be reachable even though ufw denied incoming traffic.
**Cause:** Docker-published ports skip ufw's INPUT rules because Docker writes its own iptables rules.
**Fix:** Bind containers to 127.0.0.1 and add a DOCKER-USER guard that allows only the LAN, the tailnet and Docker bridges.

## Nextcloud behind Tailscale serve
**Problem:** Nextcloud misbehaved behind the proxy, and brute-force protection saw every request as coming from the proxy.
**Cause:** It needed `overwritehost`, `overwriteprotocol`, `trusted_proxies` and `forwarded_for_headers` set so it trusts the proxy and reads the real client IP. Its self-connectivity setup checks still fail because serve only listens on the tailscale0 interface.
**Fix:** Set those options. The failing setup checks are a known, accepted warning.

## Cooling under load
**Problem:** Unsure whether the small chassis could handle sustained load.
**Cause:** A 2-minute all-core load peaked at 88 C with thermal throttling, then recovered to 51 C idle within 60 seconds.
**Fix:** Accepted as is. Video transcoding uses the iGPU (Quick Sync), and only bulk machine-learning jobs are CPU bound.

## Reboot test
**Problem:** A host that works until its first reboot is not reliable.
**Cause:** Restart policies and enabled units are easy to assume and easy to get wrong.
**Fix:** I did a cold boot and checked that every container, the serve config and every timer returned unattended. It was verified rather than assumed.

## Database dumps before file backups
**Problem:** A restic snapshot of live Postgres data directories is not guaranteed to be consistent.
**Cause:** Files change while restic reads them.
**Fix:** Dumps run first at 02:30 and 02:40 into `/srv/data/backups`, and the 03:00 restic run picks them up.
