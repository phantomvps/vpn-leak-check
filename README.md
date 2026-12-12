# Test and fix VPN leaks, kill switch and split tunnelling

Practical notes maintained by [PhantomVPS](https://phantomvps.com/?ref=github).

## How to test and fix VPN leaks

A VPN can show "connected" while some traffic still takes the ordinary route. The four usual suspects are your IPv4 address, DNS lookups, IPv6 and the browser's WebRTC feature. Each can be tested in a few minutes.

### Take a baseline first

A leak test is a comparison. With the VPN **off**, note your public IPv4 address, IPv6 address if you have one, and the DNS servers a test site reports. Then connect and repeat. Anything from the first list that still appears is a leak.

In a terminal (on Windows type `curl.exe` instead of `curl`):

```
curl -4 https://api.ipify.org
curl -6 https://api6.ipify.org
```

The first shows your public IPv4 address. The second shows IPv6, and failing is normal if you have no IPv6 connection. These requests go to a third-party service, which will see your address; that is the point of the test. Browser-based test pages such as ipleak.net, dnsleaktest.com and browserleaks.com show similar information.

### DNS leaks

DNS turns names into addresses. If lookups still go to your internet provider's resolver, it learns which domains you visit even though the connections themselves go through the tunnel. In the test results, you should see the resolver you expect, not your provider's.

Check which resolvers the system uses. Windows PowerShell:

```
Get-DnsClientServerAddress
Resolve-DnsName example.com
```

Linux with systemd-resolved:

```
resolvectl status
```

A stricter Linux test watches the physical interface while you browse. Replace `eth0` with your interface name (see `ip link`):

```
sudo tcpdump -ni eth0 port 53
```

With a full tunnel, you should see no ordinary DNS queries from your machine to the internet here. Queries to your router are a leak too, because the router passes them on.

**Fixes:** set a DNS server in the VPN configuration (in WireGuard, a `DNS =` line under `[Interface]`) and make sure that server is reached through the tunnel. On Linux, wg-quick applies this line using `resolvconf`, so that tool must be available. On Windows, which can send lookups over several adapters, the Group Policy setting "Turn off smart multi-homed name resolution" (under Network, DNS Client) can help if your VPN client does not already block other DNS traffic.

Browsers can also use their own encrypted DNS (DNS over HTTPS). A test then shows the browser's resolver instead of the VPN's. That is not your provider seeing your lookups, but it is another company seeing them. Review the DNS over HTTPS setting in Firefox, or "Use secure DNS" in Chrome.

### IPv6 leaks

This is the one many people miss. A VPN configured only for IPv4 leaves IPv6 on the normal route, and many sites prefer IPv6 when it is available. If `curl -6` or a test page shows your own provider's IPv6 address while connected, you have a leak.

**Fixes, best first:**

1. Carry IPv6 through the VPN, if your server supports it.
2. Route IPv6 into the tunnel even without server support. In WireGuard use `AllowedIPs = 0.0.0.0/0, ::/0` and give the interface a private IPv6 address. IPv6 connections then fail instead of going around, and most programs fall back to IPv4.
3. Block outgoing IPv6 in your firewall while the VPN is up.

Turning IPv6 off for the whole system works but is a blunt tool and easy to forget. Test again after any change, and again on mobile data, since networks differ.

### WebRTC leaks

WebRTC powers browser calls. To find a direct path, it collects candidate network addresses, and a web page can read them. Modern browsers often replace local addresses with random `.local` names, but a public address learned from a STUN server can still appear. With split tunnelling or several interfaces, that may be your real one.

Run a WebRTC test page with the VPN on. Seeing the VPN's address is fine. Seeing your provider's public IPv4 or IPv6 address is a leak.

**Firefox:** in `about:config`, setting `media.peerconnection.ice.default_address_only` to `true` limits candidates to the default route. Setting `media.peerconnection.enabled` to `false` turns WebRTC off, which breaks most browser calls and meetings.

**Chrome and Chromium-based browsers:** the `WebRtcIPHandling` policy accepts values such as `default_public_interface_only` or the stricter `disable_non_proxied_udp`. The strict one can degrade or break calls.

### Test the moments when leaks happen

A single test on a calm connection misses a lot. Repeat after:

- waking the computer from sleep;
- switching between Wi-Fi, cable and mobile data;
- disconnecting the server or stopping the VPN unexpectedly;
- rebooting, before you open the VPN;
- operating system, browser or VPN app updates.

If traffic continues normally when the tunnel drops, you need a kill switch. Remember what a clean result means: your tested traffic used the tunnel. It does not stop sites recognising you by cookies or logins.

| Symptom | Likely cause |
|---|---|
| Old IPv4 address shown | Not connected, or the route is not a full tunnel |
| Provider's DNS shown | No DNS set in the VPN, or an app overrides it |
| Provider's IPv6 shown | IPv6 not routed into the tunnel |
| Leak only in one browser | WebRTC, browser DNS, or an extension or proxy setting |

### Testing your own server

If you run the VPN yourself, follow <a href='/blog/wireguard-vpn-on-a-vps'>WireGuard on a VPS</a> and run these checks after setup. With our <a href='/products/fast-vps'>VPS plans</a> you get root access to configure DNS and IPv6 yourself, so ask support about IPv6 before ordering if you need it, and use the server within the <a href='/aup'>acceptable use policy</a>.

### Questions

**Is it a leak if the DNS test shows a public resolver, not my VPN provider?**

Not necessarily. It may be the resolver your VPN or browser is set to use. It is a problem if you see your internet provider's resolver or one you did not expect.

**Do I have an IPv6 leak if the IPv6 test fails completely?**

No. A failed IPv6 request means no IPv6 path was found, so nothing was exposed over it in that test.

**Should I disable WebRTC entirely?**

Only if you do not use browser calls or screen sharing. Restricting which addresses it can use is often enough.

**How often should I test?**

After setup, after major updates or configuration changes, and when you start using a new network.

Web version: https://phantomvps.com/blog/test-and-fix-vpn-leaks?ref=github

## WireGuard kill switch and split tunnelling

A kill switch stops traffic from going around the VPN. Split tunnelling deliberately lets some traffic go around it. WireGuard can do both, but the method differs on each system.

### AllowedIPs decides what enters the tunnel

In a client configuration, `AllowedIPs` under `[Peer]` lists the destinations sent to that peer.

| AllowedIPs | Effect |
|---|---|
| `0.0.0.0/0, ::/0` | Full tunnel for IPv4 and IPv6 |
| `10.0.0.0/24` | Only that private network uses the VPN |
| `0.0.0.0/0` alone | IPv4 tunnelled; IPv6 keeps its normal route |

The addresses above are examples. A split tunnel is not a privacy mode: everything outside the list uses your normal connection and real IP address. Check DNS too. If the configured DNS server is outside the listed ranges, lookups may not go through the tunnel.

**Warning:** do not enable a full tunnel or kill switch on a remote machine you manage over SSH unless you have console access. You can cut off your own session.

### Windows

In the official WireGuard app, edit the tunnel. With a single peer and a `/0` entry in AllowedIPs, the editor offers a checkbox, **Block untunneled traffic (kill-switch)**. It adds firewall rules that block traffic outside the tunnel, with narrow exceptions such as DHCP. If the configuration sets DNS servers, port 53 traffic is allowed only to them.

Side effect: printers, file shares and other devices on your local network may stop working. Unticking the box changes the routes to `0.0.0.0/1, 128.0.0.0/1` (and `::/1, 8000::/1` for IPv6). Nearly everything still goes through the VPN, but the strict blocking is gone.

For split tunnelling, list only the networks you want, for example `AllowedIPs = 10.0.0.0/24`. This selects by destination address, not by program, and the kill switch does not apply without a `/0` entry.

### Linux with wg-quick

The wg-quick manual gives a firewall-based kill switch. This version covers IPv4 and IPv6; add the lines under `[Interface]` in `/etc/wireguard/wg0.conf`, with a full tunnel in AllowedIPs:

```
PostUp = iptables -I OUTPUT ! -o %i -m mark ! --mark $(wg show %i fwmark) -m addrtype ! --dst-type LOCAL -j REJECT
PostUp = ip6tables -I OUTPUT ! -o %i -m mark ! --mark $(wg show %i fwmark) -m addrtype ! --dst-type LOCAL -j REJECT
PreDown = iptables -D OUTPUT ! -o %i -m mark ! --mark $(wg show %i fwmark) -m addrtype ! --dst-type LOCAL -j REJECT
PreDown = ip6tables -D OUTPUT ! -o %i -m mark ! --mark $(wg show %i fwmark) -m addrtype ! --dst-type LOCAL -j REJECT
```

It rejects outgoing packets that are neither going into the tunnel nor part of the encrypted WireGuard connection itself.

This also blocks your local network. To allow it, add these two lines after the ones above, changing the range to yours:

```
PostUp = iptables -I OUTPUT -d 192.168.1.0/24 -j ACCEPT
PreDown = iptables -D OUTPUT -d 192.168.1.0/24 -j ACCEPT
```

Limits worth knowing:

- The rules exist only after the tunnel has started. `sudo systemctl enable wg-quick@wg0` starts it at boot, but there can still be a gap before that.
- `wg-quick down` removes them, so a deliberate disconnect restores normal access.
- They filter the host's own outgoing traffic, not forwarded traffic from containers or virtual machines.
- If your server's endpoint is an IPv6 address, you may need an exception for neighbour discovery.

For split tunnelling, narrow AllowedIPs and leave out the kill switch lines. To choose by application, WireGuard's documentation describes using network namespaces, which is more advanced.

### Android

**Per-app split tunnel:** in the WireGuard app, edit the tunnel and open the applications selection. You can either exclude chosen apps from the VPN or include only chosen apps. You cannot combine both lists. In configuration text these are `ExcludedApplications` or `IncludedApplications` under `[Interface]`.

**Kill switch:** this is an Android system feature. Open Settings, Network & internet, VPN, tap the settings icon next to WireGuard, then turn on **Always-on VPN** and **Block connections without VPN**. Names and menu positions vary between phone makers.

Two things surprise people. With blocking on, apps you left out of the VPN can lose their connection entirely, so exclusions and strict blocking do not mix well. And Mullvad has reported that Android sends some connectivity checks outside the VPN even with this setting on, so do not treat it as absolute.

### Test it, do not assume it

1. Connect and confirm a handshake (`sudo wg show` on Linux, or the app's tunnel details).
2. On Linux, try to bypass the tunnel, replacing eth0 with your interface: `curl --interface eth0 https://api.ipify.org`. With the kill switch working, it should fail.
3. Stop the VPN service on the server, then try to browse from the client. Pages should not load.
4. For split tunnels, compare `ip route get` for an address inside and outside the range on Linux.
5. Repeat after sleep, a network change and a reboot, and check for DNS and IPv6 leaks.

If you lose all connectivity, deactivate the tunnel (Windows, Android) or run `sudo wg-quick down wg0` (Linux). A captive portal on hotel Wi-Fi often needs you to sign in before the VPN can connect.

### The server side

For the other end, see <a href='/blog/wireguard-vpn-on-a-vps'>WireGuard on a VPS</a>. You can run it on our <a href='/products/fast-vps'>VPS plans</a> with root access, for lawful use within the <a href='/aup'>acceptable use policy</a>.

### Questions

**Do I need a kill switch with a split tunnel?**

A strict kill switch conflicts with split tunnelling, because it blocks the traffic you meant to leave outside. Decide which matters more for that device.

**Why did my printer disappear after enabling the kill switch?**

Local network traffic is being blocked along with other non-tunnel traffic. On Linux you can allow your local range; on Windows you can untick the blocking option, accepting weaker protection.

**Does the kill switch stop DNS leaks?**

It helps by blocking traffic outside the tunnel, but you should still set a DNS server and test. Browser encrypted DNS and allowed local ranges can change where lookups go.

**Can WireGuard on Windows exclude one application?**

The official configuration splits by destination address, not by program. Per-app selection is available in the Android app.

Web version: https://phantomvps.com/blog/vpn-kill-switch-and-split-tunnelling?ref=github

---

Text licensed under [CC BY 4.0](LICENSE). More guides: [phantomvps.com/blog](https://phantomvps.com/blog?ref=github) and [phantomvps.github.io](https://phantomvps.github.io/).

## Docs and mirrors

- Docs: [WireGuard ready app docs](https://phantomvps.com/docs/app-wireguard?ref=github)
- Primary repository: [GitHub](https://github.com/phantomvps/vpn-leak-check). Read-only mirror: [GitLab](https://gitlab.com/phantomvps/vpn-leak-check), synced daily. Please open issues and pull requests on GitHub.
