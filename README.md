*This project has been created as part of the 42 curriculum by fyagbasa.*

# NetPractice

## Description

**NetPractice** is a practical networking exercise from the 42 curriculum designed to introduce the fundamentals of computer networking and TCP/IP addressing.

The goal of the project is to troubleshoot and configure small-scale simulated networks across **10 progressive levels** using a browser-based training interface. Starting from simple point-to-point host connections and advancing to multi-router topologies connected to the Internet, each level requires diagnosing why devices cannot communicate and adjusting editable fields (IP addresses, subnet masks, default gateways, and static routing entries) until every communication goal succeeds.

### Overview of Levels

- **Levels 1–2**: Basic IPv4 addressing and subnet masks on directly connected hosts.
- **Levels 3–4**: Local networks with Layer 2 switches and introduction to router interfaces.
- **Levels 5–6**: Routing across subnets with default gateways and connecting a local network to the Internet.
- **Levels 7–8**: Multi-router architectures, subnetting, route aggregation, and bidirectional static routes.
- **Levels 9–10**: Complex multi-subnet topologies combining public IP allocation, Variable Length Subnet Masking (VLSM), supernetting, and full end-to-end routing to and from the Internet.

## Instructions

No compilation or external package installation is required for this project. All exercises are completed in a local web browser using the NetPractice interface provided on the 42 intranet project page.

### Running the Training Interface

1. Download the archive attached to the NetPractice project page on the 42 intranet and extract it into a local directory (outside of your submission repository).
2. Navigate to the extracted folder and launch the training interface with:
   ```bash
   ./run.sh
   ```
   This script starts a local web server and opens the interface in your default web browser.
3. If `run.sh` does not work on your system, start a local HTTP server manually from the extracted directory:
   ```bash
   python3 -m http.server 49242
   ```
   Then open `http://localhost:49242` in your web browser (you may use any available port).
4. On the welcome screen:
   - Select the **Training** tab and enter your 42 intranet login (`fyagbasa`) so the interface generates your personal level configurations.
   - Select the **Evaluation** tab to generate randomized configurations for practice or during peer-evaluation.

### Solving Levels and Exporting Configurations

1. For each level (1 through 10), inspect the network diagram, the communication goals at the top of the page, and the packet trace logs at the bottom.
2. Modify the unshaded (editable) IP address, subnet mask, route, and gateway fields to make all goals pass.
3. Click **Check again** to validate your configuration.
4. Once all goals are marked **OK**, click **Get my config** to export the level's configuration file (`level1.json` through `level10.json`) **before** clicking **Next level**.

### Submission Requirements

- Exactly **10 exported configuration files** (one per level: `level1.json`, `level2.json`, `level3.json`, `level4.json`, `level5.json`, `level6.json`, `level7.json`, `level8.json`, `level9.json`, and `level10.json`) must be placed at the **root of the Git repository**.
- All 10 files must be generated using your personal 42 intranet login (`fyagbasa`) in the **Training** tab.
- A `README.md` file must be present at the root of the Git repository.
- Do not include the subject PDF or the NetPractice web application files in the submitted repository.

## Resources

### Networking Concepts Studied

- **TCP/IP Addressing**: IPv4 32-bit binary and dotted-decimal representation, network vs. host portions, network addresses, broadcast addresses, usable host ranges, and public vs. private (RFC 1918) address spaces.
- **Subnet Masks & CIDR**: Dotted-decimal subnet masks and CIDR prefix notation (`/n`), dividing address spaces into non-overlapping subnets, Variable Length Subnet Masking (VLSM), and route summarization (supernetting).
- **Default Gateways & Routing Tables**: Forwarding packets to remote networks via next-hop gateways, default routes (`0.0.0.0/0` or `default`), static routes, longest prefix match, and ensuring symmetric return paths.
- **Routers and Switches**: Understanding switches as Layer 2 devices that connect hosts within a single broadcast domain (same subnet) and routers as Layer 3 devices whose interfaces separate distinct subnets and forward packets between them.
- **OSI Layers**: The 7-layer OSI reference model and its mapping to the TCP/IP suite, with particular focus on Layer 2 (Data Link — switches, frames) and Layer 3 (Network — IP addressing, routers, packets).

### References

- [RFC 791 — Internet Protocol (IPv4)](https://datatracker.ietf.org/doc/html/rfc791)
- [RFC 1918 — Address Allocation for Private Internets](https://datatracker.ietf.org/doc/html/rfc1918)
- [RFC 4632 — Classless Inter-Domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc4632)
- [Cloudflare Learning Center — What is a subnet?](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
- [Cloudflare Learning Center — What is the OSI Model?](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- [Beej's Guide to Network Concepts](https://beej.us/guide/bgnet0/)

### Use of AI

AI assistance was used for the following specific tasks:
- Validating the syntax and subnet/routing math of the already exported `level1.json`–`level10.json` configuration files and reviewing repository compliance against the subject.
- Reviewing core networking concepts (CIDR subnetting, VLSM, routing logic, and OSI/TCP-IP models) to prepare for peer-evaluation.
- Structuring and drafting this `README.md` documentation to ensure all required sections from the subject were covered accurately.

All 10 NetPractice levels were solved and exported directly using the official NetPractice training interface.
