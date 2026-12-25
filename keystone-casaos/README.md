# Keystone for CasaOS

This setup runs [Keystone](https://github.com/seeARMS/keystone) on CasaOS. Keystone is a virtual UniFi **AI Key** and **AI Port**. UniFi Protect adopts it and uses it for AI analysis.

Keystone is a third-party project. Ubiquiti does not support it. A Protect update can break it.

## Before you start

- UniFi console with Protect 7.3 or later. Keystone does not replace the console.
- CasaOS host on the same LAN as the console, with a fixed IP address.
- RAM: 4 GB minimum, 8 GB recommended.

## Select a file

| Host | File |
| --- | --- |
| x86 without a GPU, ARM64, AMD GPU | `docker-compose.yml` |
| NVIDIA GPU (GTX 16 / RTX 20 or newer) | `docker-compose.nvidia.yml` |
| Intel iGPU or Arc | `docker-compose.intel.yml` |

If you are not sure, use `docker-compose.yml`. These features do not need a GPU.

## Install

1. Make sure that host ports 443, 5432, 8080, 8088 and UDP 10001 are free:

   ```bash
   sudo ss -lntup | grep -E ':(443|5432|8080|8088|10001) '
   ```

   No output means that the ports are free. If a port is in use, see [Port conflict](#port-conflict).
2. In CasaOS, open **App Store > Custom Install > Import**. Paste the file.
3. Set `KEYSTONE_CONTROLLER_HOST` to the IP address of the console.
4. Install. The first start downloads the AI models.
5. Open the dashboard: `http://CASAOS-IP:8088`.

## Set up Protect

1. Open **UniFi Devices**. Adopt the **AI Key**, then the **AI Port**. If Protect asks for a login, use `ubnt` / `ubnt`.
2. Open **Settings > Intelligence**. Set **Basic Understanding** to off, then on. Select **Apply Changes**.
3. Turn on **Smart Detections** for each camera.
4. G4/G5 cameras: under **Legacy Camera Enhancement**, turn on **Face Recognition** and **License Plate Recognition**.
5. Third-party cameras: pair each ONVIF camera with the AI Port. Then turn on its smart detections, **Face** and **License Plate**.

Test: wait for a new event, then search for it in Protect (example: "red car").

## Port conflict

Protect uses fixed ports. If another app uses one, give Keystone its own IP address. This needs wired Ethernet.

1. Find the network interface name (example: `eth0`):

   ```bash
   ip route show default
   ```

2. In the compose file, replace `network_mode: host` with:

   ```yaml
       networks:
         lan:
           ipv4_address: 192.168.1.50   # a free IP address, outside the DHCP range
   ```

3. Add this at the end of the file:

   ```yaml
   networks:
     lan:
       driver: macvlan
       driver_opts:
         parent: eth0
       ipam:
         config:
           - subnet: 192.168.1.0/24
             gateway: 192.168.1.1
   ```

4. Open the dashboard at the new IP address. The CasaOS host itself cannot reach this address. Use a different device. The CasaOS app icon opens the wrong address.

## Problems

| Problem | Correction |
| --- | --- |
| Container restarts again and again | Read the container log. Usual causes: incorrect console IP address, or a port in use. |
| Keystone is not in UniFi Devices | Put the host on the same VLAN as the console, or read [Adopting across VLANs](https://keystone.armstr.ng/docs/networking/ports-and-vlans/#adopting-across-vlans). |
| Log shows `unauthorized peer <IP>` | Add `KEYSTONE_CONTROLLER_TRUSTED_PEERS: "<IP>"` to `environment`, if that IP address is your console. |
| Not enough RAM | Set `KEYSTONE_EMBEDDINGS_QUANTIZATION` to `int8`. |

## Privacy and license

- The dashboard has no login. All devices on the LAN can see recent events. To close it, set `KEYSTONE_WEB_BIND_HOST` to `127.0.0.1`.
- The default face models are licensed for non-commercial research only. Local laws can apply to face recognition. To turn it off, set `KEYSTONE_FACES_ENABLED` to `false`.
- Do not open these ports to the internet.
