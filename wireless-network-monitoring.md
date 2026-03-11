# Wireless & Network Monitoring Projects

Hands-on projects for understanding what devices passively reveal about themselves. All projects focus on your own network/devices and passive observation of public broadcasts.

---

## Project 1: What Does YOUR Traffic Reveal?

Start with yourself — what are your own devices leaking?

**Tools:** Wireshark (free, runs on Mac)

**Setup:**
```bash
# Install Wireshark via Homebrew
brew install --cask wireshark
```

**The project:**
- Capture traffic on your own network
- See what your devices broadcast in plaintext
- Find: DNS queries (sites you visit), mDNS/Bonjour announcements, SSDP discovery, unencrypted requests
- You'll be surprised what chatty services run in the background

**What you'll learn:** Even "idle" devices constantly announce themselves, query services, leak hostnames and sometimes more.

---

## Project 2: WiFi Probe Request Analysis

Devices constantly shout "Hey, is [Network Name] here?" for every network they remember.

**The project:**
- Put your Mac's WiFi into monitor mode
- Capture probe requests
- See what network names YOUR devices are looking for
- Reveals travel history, workplace names, home networks

**Commands:**
```bash
# Check if your Mac supports monitor mode
system_profiler SPAirPortDataType

# Scan nearby networks
sudo /System/Library/PrivateFrameworks/Apple80211.framework/Resources/airport -s
```

**macOS method:**
- Hold Option + click WiFi icon -> "Open Wireless Diagnostics"
- Window menu -> Sniffer
- This captures WiFi frames including probes

**What you'll learn:** Your phone might be broadcasting "Marriott_Guest" "SFO_Free_WiFi" "Mom's House" everywhere you go.

---

## Project 3: Bluetooth Device Discovery

Bluetooth devices broadcast constantly — names, device types, sometimes more.

**Setup:**
```bash
brew install blueutil

# Scan for discoverable devices
blueutil --inquiry
```

**Advanced:** Use a Bluetooth exploration app or write a Python script with `bluescan` to see:
- Device names people chose (often revealing)
- Device types
- Manufacturer info

**What you'll learn:** Nearby devices like "John's AirPods Pro" and "BMW Audio" are broadcasting 24/7.

---

## Project 4: Map Your Own Network's Attack Surface

**Tools:** nmap (on YOUR network only)

**Setup:**
```bash
brew install nmap

# Scan your own network
nmap -sn 192.168.1.0/24          # Find all devices
nmap -sV 192.168.1.x             # Find services on a device
nmap -A 192.168.1.x              # Aggressive scan - OS detection, versions
```

**The project:**
- Find every device on your home network
- Discover what services each device exposes
- Check your router, smart TV, IoT devices
- Find the random web servers and open ports you didn't know existed

**What you'll learn:** Your "smart" devices are probably running ancient software with open admin panels.

---

## Project 5: mDNS/Bonjour Service Discovery

Devices advertise services via multicast DNS. Your Mac does this natively.

**Commands:**
```bash
# See what services are advertised on your network
dns-sd -B _services._dns-sd._udp local.

# Browse for specific services
dns-sd -B _http._tcp local.
dns-sd -B _ssh._tcp local.
dns-sd -B _printer._tcp local.
```

**What you'll learn:** Devices announce "I have a web server!" "I accept SSH!" "I'm a printer!" to everyone on the network.

---

## Project 6: Build a WiFi Monitoring Station

**Hardware upgrade:** $20 USB WiFi adapter that supports monitor mode (the built-in Mac WiFi is limited)

**Recommended:** Alfa AWUS036ACH or similar RTL8812AU-based adapter

**Capabilities:**
- Full monitor mode packet capture
- See all WiFi frames in your environment
- Management frames, beacon frames, probe requests/responses
- Deauth frames (see if anyone's doing WiFi attacks nearby)

---

## Ethical Considerations

| What You're Doing | Why It's Probably Fine | Why It Feels Gray |
|-------------------|------------------------|-------------------|
| Capturing probe requests | They're broadcast openly | Reveals info people don't know they're sharing |
| Seeing Bluetooth names | Devices advertise intentionally | "John Smith's iPhone" is PII-adjacent |
| Finding open services | They're publicly reachable | Feels like casing |
| Mapping nearby WiFi | Beacons are public broadcasts | Aggregated = surveillance |

**The ethical line:** Observe and learn vs. exploit and intrude. Knowing your neighbor has an open Chromecast is observation. Casting to it uninvited crosses the line.

---

## Suggested Progression

1. Start with Wireshark on your own traffic
2. Scan your own network with nmap
3. Explore mDNS services on your LAN
4. Capture WiFi with Wireless Diagnostics
5. Add a monitor-mode adapter for deeper WiFi analysis
6. Build toward understanding the full broadcast landscape around you

---

## Resources

- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [nmap Reference Guide](https://nmap.org/book/man.html)
- [Apple Wireless Diagnostics](https://support.apple.com/guide/wireless-diagnostics/welcome/mac)
