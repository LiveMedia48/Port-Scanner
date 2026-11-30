<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&duration=2500&pause=800&color=FF0000&center=true&vCenter=true&width=600&lines=LiveMedia+Port+Scanner;Network+Reconnaissance;Fast.+Multi-threaded.+Powerful." alt="Typing SVG" />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Networking-00FF41?style=for-the-badge&logo=network-wired&logoColor=black" alt="Networking" />
  <img src="https://img.shields.io/badge/Cybersecurity-FF0000?style=for-the-badge&logo=shield&logoColor=white" alt="Cybersecurity" />
</p>

---

### `> whoami`

```bash
$ echo "A fast, multi-threaded port scanner written in Python to discover open ports on a target host."
A fast, multi-threaded port scanner written in Python to discover open ports on a target host.
```

### `> cat /etc/features.conf`

```yaml
⚡ Multi-threaded:
  - Scans multiple ports simultaneously for blazing fast results.
🎯 Custom Port Ranges:
  - Specify exactly which ports you want to scan.
🛠️ Banner Grabbing:
  - Identifies the service running on the open port.
```

### `> ./installation.sh`

```bash
# 1. Clone the repository
git clone https://github.com/LiveMedia48/Port-Scanner.git

# 2. Navigate to the directory
cd Port-Scanner

# 3. Install dependencies (if any)
pip install -r requirements.txt
```

### `> ./run.sh`

```bash
python scanner.py -t 192.168.1.1 -p 1-1000
```
*Replace `192.168.1.1` with your target IP and `1-1000` with your desired port range.*

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:FF0000,100:000000&height=100&section=footer&text=Hack+the+Planet&fontSize=24&fontColor=FF0000&animation=twinkling" width="100%"/>
</div>

> ⚠️ **Disclaimer:** This tool is for educational purposes only. Do not use it to scan networks without permission. The author is not responsible for any misuse.

## Live Media clone banner

To show the Live Media banner immediately before Git's normal clone progress when cloning repositories owned by `LiveMedia48`, enable the optional shell integration once:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/LiveMedia48/LiveMedia48-Template/main/scripts/install-live-media-clone-banner.sh)
```

After installation, use the normal `git clone` command. The banner appears only for `github.com/LiveMedia48/` clone URLs; other Git commands and other owners' repositories are unaffected. This is opt-in because GitHub does not run repository scripts during an ordinary clone.
