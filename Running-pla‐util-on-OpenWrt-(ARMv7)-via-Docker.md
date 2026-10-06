The information below was contributed by Allan Mancera ([Shadow13969](https://github.com/Shadow13969)) in Issue #17.

***

Hi! Just wanted to share that I got pla-util running on OpenWrt using a router with enough storage (extroot/overlay on SSD).

I built it inside an ARMv7 Docker container with gprbuild + libpcap-dev, and it works perfectly with host network, detecting real PLC devices without issues.

Leaving the full setup below in case someone wants to reproduce it (or in case I forget how I did it later 😄).

Thanks for the project — it was fun getting it to run in a place it probably wasn’t designed for.

🟦 Environment

- Router: Linksys WRT1200N
- Storage: extroot/overlay on SSD (256GB) via USB
- OS: OpenWrt 25.x
- Runtime: Docker, Containerd, Dockerd and Dockerman (installed via apk, since OpenWrt 25.x no longer uses opkg)
- Network mode: host network
- Architecture: ARMv7
- Build method: Docker container with Ada toolchain

🟧 Dockerfile used to build pla-util (ARMv7)

```
FROM arm32v7/debian:stable

RUN apt-get update && apt-get install -y \
    gprbuild \
    libpcap-dev \
    git \
    make \
    gcc \
    g++ \
    bash

WORKDIR /opt/build
RUN git clone https://github.com/serock/pla-util.git
WORKDIR /opt/build/pla-util

RUN make
CMD ["bash"]
```

Build:

`docker build -t pla-util-builder .`

Run:

`docker run -it --network host -v /opt/docker/pla-util:/opt/build pla-util-builder`

🟩 Running pla-util inside the router

Inside the container:

`./pla-util`

It immediately detected real PLC devices on the network:

- MAC addresses
- PHY TX/RX
- MIMO values
- Link speeds
- Topology info

Everything worked as expected.

🟦 Notes

- host network mode is required so the container can access raw Ethernet frames.
- libpcap-dev is mandatory for the build.
- The router must have enough storage (extroot/SSD recommended).
- Works fine even on older ARMv7 hardware.
- **Important:** On OpenWrt, eth0 cannot be used — it reports EN10MB and pla-util cannot capture PLC frames on it. Use lan1 or br-lan, which do expose real LAN traffic and allow PLC discovery to work correctly.
- **PATH reminder:** If pla-util is built inside the Docker container, the binary ends up in /opt/build/pla-util. 
To run it easily, either call it with the full path or add it temporarily to your PATH:
`export PATH=$PATH:/opt/build/pla-util`
This avoids the “command not found” issue when running pla-util from a fresh shell.

🟩 Conclusion

pla-util runs perfectly on OpenWrt via Docker on ARMv7 hardware.
