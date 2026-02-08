
## **L01_intro_2up.pdf – Introduction to Networking & TCP/IP**

**===== Page 1 =====**
*   **Topic:** Course Introduction.
*   **Notes:** Lecture 1 of CSE 156: Network Programming.

**===== Page 2 =====**
*   **Topic:** Layered Architecture and Ethernet.
*   **Notes:**
    *   Network protocols are organized in a **stack** (e.g., TCP/IP model).
    *   **Transport Layer:** Provides end-to-end delivery (TCP, UDP).
    *   **Ethernet (Data Link Layer):** Widely used LAN technology. Originally a shared medium (CSMA/CD), now often point-to-point.

**===== Page 3 =====**
*   **Topic:** Ethernet Frame and Addressing.
*   **Notes:**
    *   **Ethernet Frame Structure:** Preamble (sync), destination/source MAC addresses, type/length, data, CRC (error check).
    *   **MAC Address:** Unique 48-bit hardware address assigned to every network interface.
    *   **Broadcast Address:** `FF:FF:FF:FF:FF:FF`.
    *   Network interfaces inspect destination MAC addresses and discard frames not intended for them.

**===== Page 4 =====**
*   **Topic:** IP (Internet Protocol).
*   **Notes:**
    *   **Network Layer (Layer 3):** Provides host-to-host packet delivery.
    *   **IP is Connectionless & Unreliable:** Each datagram is independent; no guarantees of delivery or correctness.
    *   **IP vs. MAC Addresses:** IP addresses are logical, hierarchical (network + host), and enable routing across different physical networks. MAC addresses are physical and flat.

**===== Page 5 =====**
*   **Topic:** IP Address Classes (IPv4).
*   **Notes:**
    *   IPv4 addresses are 32-bit logical addresses.
    *   **Classful Addressing:**
        *   **Class A:** 1.0.0.0 to 126.0.0.0 (Large networks, 16M hosts).
        *   **Class B:** 128.0.0.0 to 191.255.0.0 (Medium networks, 65K hosts).
        *   **Class C:** 192.0.0.0 to 223.255.255.0 (Small networks, 254 hosts).
        *   **Class D:** Multicast.
        *   **Class E:** Reserved.

**===== Page 6 =====**
*   **Topic:** Host vs. Network Addresses.
*   **Notes:**
    *   **Host Address:** IP address assigned to a single interface.
    *   **Network Address:** An IP address with a Host ID of all 0s (e.g., 192.168.1.0). Refers to the entire network.
    *   A host can have multiple interfaces and therefore multiple IP addresses.

**===== Page 7 =====**
*   **Topic:** Subnetting.
*   **Notes:**
    *   **Subnetting:** Divides a larger network into smaller subnetworks for better management and routing.
    *   **Subnet Mask:** A 32-bit number that distinguishes the Network+Subnet portion from the Host portion (1s for network/subnet, 0s for host). Example: `/24` means first 24 bits are network/subnet.
    *   **Subnet Broadcast:** Host ID of all 1s.

**===== Page 8 =====**
*   **Topic:** Address Resolution.
*   **Notes:**
    *   IP addresses must be mapped to hardware (MAC) addresses for delivery on a local network.
    *   This mapping process is called **address resolution**.

**===== Page 9 =====**
*   **Topic:** ARP (Address Resolution Protocol).
*   **Notes:**
    *   **ARP** resolves an IP address to a MAC address on the same local network.
    *   Uses **broadcast** to ask "Who has this IP?". The target host replies with its MAC address.
    *   Hosts cache ARP results in an **ARP table**.

**===== Page 10 =====**
*   **Topic:** IP Datagram Header and Fragmentation.
*   **Notes:**
    *   **IP Header:** Contains fields like Version, TTL, Protocol, Source/Destination IP, Checksum.
    *   **Fragmentation:** An IP datagram may be split into smaller **fragments** if it exceeds a link's **MTU (Maximum Transmission Unit)**.
    *   **Reassembly** is done only at the **final destination**.
    *   If any fragment is lost, the entire datagram is discarded.

**===== Page 11 =====**
*   **Topic:** ICMP (Internet Control Message Protocol).
*   **Notes:**
    *   **ICMP** is used by network devices to send **error messages** and operational information (e.g., `ping`, `traceroute`).
    *   ICMP messages are encapsulated in IP datagrams.
    *   Example errors: Destination Unreachable, Time Exceeded, Parameter Problem.
    *   Error messages include the IP header + first 8 bytes of the original datagram.

**===== Page 12 =====**
*   **Topic:** (Diagram/Placeholder)
*   **Notes:** Likely a detailed diagram of an ICMP message format.

**===== Page 13 =====**
*   **Topic:** Transport Layer & TCP/IP Hourglass Model.
*   **Notes:**
    *   **Transport Layer (TCP, UDP, SCTP):** Provides logical channels to applications.
    *   Applications choose transport protocol based on needs: reliability (TCP) vs. low delay (UDP).
    *   **Hourglass Model:** A wide variety of applications and link-layer technologies all converge on a single Internet Layer (IP). IP provides the universal "waist" of the hourglass.

**===== Page 14-15 =====**
*   **Topic:** TCP/IP Addressing and Ports.
*   **Notes:**
    *   A TCP/IP endpoint is identified by: **IP Address (Network)** + **Port Number (Transport)** + **Protocol (TCP/UDP)**.
    *   **Ports:** 16-bit integers that multiplex/demultiplex data to the correct application process.
    *   **Well-known ports:** 0-1023 (e.g., 22/SSH, 80/HTTP).
    *   **Registered ports:** 1024-49151.
    *   **Dynamic/Private ports:** 49152-65535.
    *   Managed by **IANA**.

**===== Page 16 =====**
*   **Topic:** Example `/etc/services` File.
*   **Notes:**
    *   The `/etc/services` file maps well-known service names to port numbers and protocols.
    *   Example entries: `ssh 22/tcp`, `ftp 21/tcp`.

**===== Page 17-21 =====**
*   **Topic:** TCP Overview.
*   **Notes:**
    *   **TCP (Transmission Control Protocol):** The dominant, reliable transport protocol.
    *   **Key Features:**
        *   **Connection-oriented:** Virtual circuit established via 3-way handshake.
        *   **Reliable:** Acknowledgments, retransmissions, sequencing.
        *   **Full-duplex:** Bi-directional data flow.
        *   **Byte stream:** Data is a continuous stream, not message boundaries.
    *   Provides flow control (window size) and congestion control.

**===== Page 22-24 =====**
*   **Topic:** TCP Connection Establishment (3-Way Handshake).
*   **Notes:**
    *   **1. SYN:** Client sends segment with random Initial Sequence Number (ISN).
    *   **2. SYN-ACK:** Server acknowledges (Client ISN+1) and sends its own ISN.
    *   **3. ACK:** Client acknowledges Server ISN+1.
    *   Connection is now established. Sequence numbers track data order.

**===== Page 25-27 =====**
*   **Topic:** TCP Data Transfer and Buffering.
*   **Notes:**
    *   **Sequence Number:** Identifies the first data byte in a segment.
    *   **Acknowledgment Number:** Indicates the next byte expected by the receiver.
    *   **Send/Receive Buffers:** TCP manages buffers for incoming/outgoing data.
    *   **Sliding Window:** The `Window` field in the TCP header tells the sender how much buffer space the receiver has.
    *   **Piggybacking:** ACKs can be sent along with data.
    *   TCP accepts out-of-order segments but delivers data in-order to the application.

**===== Page 28 =====**
*   **Topic:** TCP Header and Control Flags.
*   **Notes:**
    *   **TCP Header Fields:** Source/Dest Port, Seq/Ack Numbers, Data Offset, Flags, Window, Checksum, Urgent Pointer.
    *   **Key Control Flags:**
        *   **SYN:** Synchronize sequence numbers (connection start).
        *   **ACK:** Acknowledgment field is valid.
        *   **FIN:** Sender is finished (connection termination).
        *   **RST:** Reset the connection (error).
        *   **PSH:** Push data to application immediately.
        *   **URG:** Urgent pointer is valid.

**===== Page 29-31 =====**
*   **Topic:** TCP Connection Termination.
*   **Notes:**
    *   Graceful termination uses a **4-segment exchange**:
        1.  Host A sends **FIN**.
        2.  Host B sends **ACK**.
        3.  Host B sends its own **FIN**.
        4.  Host A sends final **ACK**.
    *   **TIME_WAIT State:** After sending the final ACK, a host remains in this state for **2*MSL** (Maximum Segment Lifetime). This ensures old duplicate segments expire and allows the final ACK to be retransmitted if lost.

**===== Page 32-33 =====**
*   **Topic:** TCP Lifecycle and Buffer Limitations.
*   **Notes:**
    *   Diagrams of TCP client/server lifecycle states.
    *   **Key Limits:**
        *   **Max IPv4 Datagram:** 65,535 bytes.
        *   **MTU:** Maximum size a link-layer frame can carry.
        *   **Path MTU:** Smallest MTU on the path between two hosts.
        *   **MSS:** Maximum Segment Size – the largest chunk of data TCP will send in one segment (negotiated during handshake).

**===== Page 34-35 =====**
*   **Topic:** UDP (User Datagram Protocol).
*   **Notes:**
    *   **UDP is:** Connectionless, unreliable, minimal transport protocol.
    *   **UDP Datagram Header:** Source Port, Destination Port, Length, Checksum, Data.
    *   No handshake, sequencing, flow control, or reliability.
    *   **Used by applications** that value speed and simplicity over reliability (e.g., DNS, NTP, VoIP, streaming).
    *   Comparison table shows which protocols (ICMP, UDP, TCP, SCTP) are used by common applications.

---

## **L02_socketOverview_2up.pdf – Socket Programming Overview**

**===== Page 1 =====**
*   **Topic:** Socket API Motivation.
*   **Notes:**
    *   TCP/IP specs don't define an API; operating systems do.
    *   **Sockets API** (from BSD Unix) is the most common standard (POSIX). Others: Winsock (Windows), TLI (System V).

**===== Page 2-3 =====**
*   **Topic:** Socket API Core Functions & File Descriptors.
*   **Notes:**
    *   Needed functions: specify endpoints, open/listen for connections, send/receive data, terminate.
    *   In Unix, **sockets are represented by file descriptors** (integers in a process's file descriptor table). They are used with `read()`, `write()`, `close()` like regular files.

**===== Page 4-5 =====**
*   **Topic:** Creating a Socket & Address Structures.
*   **Notes:**
    *   `socket(int family, int type, int protocol)`: Creates a socket descriptor.
        *   `family`: `AF_INET` (IPv4), `AF_INET6` (IPv6).
        *   `type`: `SOCK_STREAM` (TCP), `SOCK_DGRAM` (UDP).
        *   `protocol`: Usually 0 for default.
    *   **Address Structures:**
        *   `struct sockaddr_in`: IPv4-specific structure (contains sin_family, sin_port, sin_addr).
        *   `struct sockaddr`: Generic structure used in socket function calls. You must **cast** `sockaddr_in*` to `sockaddr*`.

**===== Page 6 =====**
*   **Topic:** Byte Order Conversion.
*   **Notes:**
    *   **Network Byte Order (Big-Endian)** is the standard for IP addresses and port numbers in headers.
    *   **Host Byte Order** can be big or little-endian.
    *   **Conversion Functions:**
        *   `htons()`: Host to Network Short (16-bit, e.g., port).
        *   `htonl()`: Host to Network Long (32-bit, e.g., IP address).
        *   `ntohs()`, `ntohl()`: Network to Host.

**===== Page 7-8 =====**
*   **Topic:** `bind()` – Assigning a Local Address.
*   **Notes:**
    *   `bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen)`
    *   Associates a socket with a local IP address and port number.
    *   **Servers:** Must bind to a well-known port.
    *   **Clients:** Can let the OS choose an ephemeral port automatically (by setting port to 0).
    *   `INADDR_ANY` (IP address `0.0.0.0`) lets the socket receive connections on any network interface.

**===== Page 9 =====**
*   **Topic:** `connect()` and `close()`.
*   **Notes:**
    *   **`connect(int sockfd, ... )`:** Client uses this to actively open a TCP connection to a server (triggers 3-way handshake). For UDP, it merely records the server's address for subsequent `send()`/`recv()`.
    *   **`close(int sockfd)`:** Terminates a TCP connection (sends FIN) or closes a UDP socket. Both sides should call `close()`.

**===== Page 10 =====**
*   **Topic:** `read()` and `write()`.
*   **Notes:**
    *   `read(int fd, void *buf, size_t count)`: Reads data from a socket (or file). Returns bytes read, 0 on EOF (connection closed), -1 on error.
    *   `write(int fd, const void *buf, size_t count)`: Writes data. May write fewer bytes than requested (e.g., interrupted by signal, buffer full). Returns bytes written.

**===== Page 11-12 =====**
*   **Topic:** `listen()` and `accept()`.
*   **Notes:**
    *   **`listen(int sockfd, int backlog)`:** Turns an unconnected TCP socket (bound to an address) into a **passive socket** that can accept incoming connections. `backlog` specifies the queue length for pending connections.
    *   **`accept(int sockfd, ... )`:** Extracts the first connection from the queue, creates a **brand new socket** for that connection, and returns its descriptor. The original listening socket continues to listen for new connections.

**===== Page 13 =====**
*   **Topic:** TCP/UDP Client-Server Call Sequence.
*   **Notes:**
    *   **TCP:** `socket()` -> `bind()` (server) -> `listen()` (server) -> `accept()` (server blocks) / `connect()` (client) -> `read()`/`write()` -> `close()`.
    *   **UDP:** `socket()` -> `bind()` (server) -> `recvfrom()`/`sendto()` (both sides). No `listen`, `accept`, or `connect` needed for basic use.

**===== Page 14-15 =====**
*   **Topic:** UDP-specific Functions: `sendto()` and `recvfrom()`.
*   **Notes:**
    *   **`sendto()`:** Sends a datagram to a specified address (IP+Port). Must specify destination address each time (unless socket is `connect()`ed for UDP).
    *   **`recvfrom()`:** Receives a datagram and also tells you who sent it (fills in the source address structure).
    *   These functions are used for connectionless communication.

---

## **L03_elemUdp.pdf – Elementary UDP Sockets**

**===== Page 1 =====**
*   **Topic:** UDP Client/Server Model.
*   **Notes:**
    *   **UDP is connectionless.** No handshake or long-term association.
    *   **Client:** Uses `sendto()` to send a datagram.
    *   **Server:** Uses `recvfrom()` to wait for a datagram from any client.
    *   Communication is message-oriented (datagrams).

**===== Page 2 =====**
*   **Topic:** `recvfrom()` and `sendto()` Functions.
*   **Notes:**
    *   `recvfrom()` blocks until a datagram arrives. Returns the sender's address.
    *   `sendto()` sends a datagram to a specified address.
    *   Receiving a zero-length datagram is valid.

**===== Page 3-5 =====**
*   **Topic:** Simple UDP Echo Client/Server Example.
*   **Notes:**
    *   **Server (`dg_echo`):** Infinite loop: `recvfrom()` -> `sendto()` (echoes back to the address returned by `recvfrom`).
    *   **Client (`dg_cli`):** Reads line from stdin, `sendto()` server, `recvfrom()` reply, prints.
    *   **Problems with this simple model:**
        *   **Lost Datagrams:** If client request or server reply is lost, the client blocks forever in `recvfrom()`. **Solution:** Set a timeout using `setsockopt(SO_RCVTIMEO)`.

**===== Page 6-7 =====**
*   **Topic:** Verifying the Response & Multihomed Servers.
*   **Notes:**
    *   A UDP client may receive a reply from an unexpected source (e.g., old reply, malicious host). Must **verify** the responder's IP/port matches the expected server.
    *   **Multihomed Server Problem:** A server with multiple IP addresses might reply from a different IP than the client sent to. Kernel chooses the source IP. Simple IP/port comparison can fail.
    *   **Solutions:** Compare hostnames via DNS reverse lookup, or have the server bind a socket to each IP address.

**===== Page 8-9 =====**
*   **Topic:** Asynchronous Errors and `connect()` with UDP.
*   **Notes:**
    *   **Asynchronous Error:** An error (like ICMP "Port Unreachable") that occurs *after* `sendto()` returns successfully. By default, these errors are **not reported** to an unconnected UDP socket.
    *   **`connect()` for UDP:** Does not perform a handshake. It simply:
        1.  **Records** the peer's IP/Port in the kernel.
        2.  Restricts communication to that one peer.
        3.  **Enables receiving asynchronous errors** (e.g., "Connection Refused").
    *   After UDP `connect()`, you can use `read()`/`write()` or `send()`/`recv()` instead of `sendto()`/`recvfrom()`.
    *   This is useful for clients that communicate with only one server, as it simplifies code and enables error reporting.
*   
Here are detailed study notes for each slide from **L04_tftp_2up.pdf** and **L05_pthreads_2up.pdf**:

---

## **L04_tftp_2up.pdf – TFTP & FTP**

**===== Page 1 =====**
*   **Topic:** Overview of TFTP and FTP.
*   **Notes:**
    *   **TFTP (Trivial File Transfer Protocol):** Simple, minimal protocol (RFC 1350).
    *   **FTP (File Transfer Protocol):** More complex, full-featured protocol (RFC 959).
    *   Both are foundational Internet protocols still in use today.

**===== Page 2 =====**
*   **Topic:** Introduction to TFTP.
*   **Notes:**
    *   **Purpose:** Only reads and writes files. Cannot list directories or perform other file operations.
    *   **Use Case:** Primarily for **bootstrapping diskless systems** (PCs, VMs, X-terminals).
    *   **Characteristics:** Simple (5 message types), runs over **UDP**, designed to fit in ROM, uses **stop-and-wait** reliability, and has **no security** (no login).

**===== Page 3-4 =====**
*   **Topic:** TFTP in the Booting Process & Protocol Basics.
*   **Notes:**
    *   Illustrates how a diskless workstation uses **TFTP** to download its boot image and OS from a server.
    *   **TFTP Protocol:** Uses 5 message types: **Read Request (RRQ)**, **Write Request (WRQ)**, **Data**, **ACK**, **Error**.
    *   Each message is a separate UDP datagram, starting with a 2-byte **opcode** in network byte order.

**===== Page 5-6 =====**
*   **Topic:** TFTP Transfer Modes.
*   **Notes:**
    *   **Two Modes:**
        1.  **octet:** For binary files (no data translation).
        2.  **netascii:** For text files. Converts line endings to/from the standard `\r\n` (CRLF) format.
    *   On Unix (which uses `\n`), the sender must convert `\n` to `\r\n`, and the receiver must strip the `\r`.

**===== Page 7-8 =====**
*   **Topic:** TFTP Message Formats (RRQ/WRQ & Data).
*   **Notes:**
    *   **RRQ/WRQ Packet:** Opcode (1 or 2), Filename (null-terminated), Mode (null-terminated), Options (optional in extensions).
    *   **Data Packet:** Opcode (3), Block Number (2 bytes, starts at 1), Data (up to 512 bytes).
    *   **ACK Packet:** Opcode (4), Block Number (acknowledges the data block received).

**===== Page 9 =====**
*   **Topic:** TFTP Error Packet & Protocol Flow.
*   **Notes:**
    *   **Error Packet:** Opcode (5), Error Code (e.g., 1=File not found, 2=Access violation), Error Message (null-terminated).
    *   Diagrams show the **stop-and-wait** flow: Client sends RRQ, Server sends Data Block 1, Client ACKs 1, Server sends Data Block 2, etc.

**===== Page 10-11 =====**
*   **Topic:** TFTP Reliability and the "Sorcerer's Apprentice" Bug.
*   **Notes:**
    *   **Original Problem:** If an ACK is lost, the server retransmits the Data packet. The client ACKs it again. If the *second* ACK is lost, the server retransmits *again*, leading to a **duplicate Data packet** and an infinite loop of retransmissions ("Sorcerer's Apprentice Syndrome").
    *   **Fix:** The sender (server) must **not retransmit a Data packet in response to a duplicate ACK**. It should only send the next data block upon receiving a *new* ACK.

**===== Page 12-13 =====**
*   **Topic:** Concurrency in TFTP Servers and Session Details.
*   **Notes:**
    *   **Concurrent Server:** A TFTP server can handle multiple clients. It can do this by forking/threading, or by creating a **new UDP port** for each transfer and having the client communicate on that new port.
    *   **End of Transfer:** There is no explicit file length field. Transfer ends when a **Data packet with less than 512 bytes** is received (could be 0 bytes for an empty file).

**===== Page 14 =====**
*   **Topic:** TFTP Limitations and Extensions.
*   **Notes:**
    *   **Max File Size:** With a 2-byte block number (max 65535) and 512-byte blocks, max size is ~33 MB. RFC doesn't address larger files.
    *   **Extensions (RFCs 2347-2349):** Allow negotiation of parameters like **timeout interval** and **block size** (blksize) for performance tuning.

**===== Page 15 =====**
*   **Topic:** (Placeholder/Diagram)
*   **Notes:** Likely a detailed diagram or table comparing TFTP and FTP features.

**===== Page 16 =====**
*   **Topic:** Introduction to FTP and its Challenges.
*   **Notes:**
    *   **Why FTP?** File transfer between **heterogeneous systems** is complex (different OSes, character sets, directory structures, file formats). FTP handles these differences.
    *   **Dual Connection Model:** FTP uses **two separate TCP connections**:
        *   **Control Connection** (port 21): For commands and responses.
        *   **Data Connection** (dynamic port): For actual file data.

**===== Page 17-18 =====**
*   **Topic:** FTP Model, Control Connection, and Commands.
*   **Notes:**
    *   **Control Connection:** Uses a TELNET-like protocol (ASCII commands and replies over port 21).
    *   **Access Control Commands:** `USER`, `PASS`, `QUIT`. **Insecure** (plaintext passwords).
    *   **Transfer Parameter Commands:** Define file attributes: `TYPE` (A=ASCII, I=Image/binary), `MODE`, `STRU`.

**===== Page 19-20 =====**
*   **Topic:** FTP Commands and User Interface.
*   **Notes:**
    *   **File Transfer Commands:** `RETR` (retrieve), `STOR` (store), `LIST` (directory listing).
    *   **Data Connection Setup Commands:** `PORT` (active mode), `PASV` (passive mode).
    *   **User Commands** (e.g., in an FTP client) map to underlying **Control Commands** (e.g., `get` -> `RETR`).

**===== Page 21-22 =====**
*   **Topic:** FTP Reply Codes.
*   **Notes:**
    *   All replies are sent over the control connection as a **3-digit code + text**.
    *   **First Digit:** Type of reply (1=Positive Preliminary, 2=Positive Completion, 3=Positive Intermediate, 4=Transient Negative, 5=Permanent Negative).
    *   **Second Digit:** Function group (0=Syntax, 1=Info, 2=Connections, 3=Auth, 5=File system).
    *   **Examples:** `200` (OK), `230` (Login OK), `331` (Password needed), `550` (Access denied).

**===== Page 23-24 =====**
*   **Topic:** FTP Data Connection Modes.
*   **Notes:**
    *   **Active Mode (PORT):** Client opens a random port, tells server (`PORT` command), server connects *to* the client on that port. Problematic with client-side firewalls.
    *   **Passive Mode (PASV):** Client asks server to open a random port (`PASV` command), server tells client which port, client connects *to* the server. Better for firewall/NAT traversal.

**===== Page 25 =====**
*   **Topic:** Summary and Comparison.
*   **Notes:**
    *   FTP is old (1971) but still widely used.
    *   **Modern Secure Alternative:** `sftp` (over SSH).
    *   **TFTP vs. FTP:**
        *   **Security:** FTP has login; TFTP has none.
        *   **Reliability:** FTP uses TCP; TFTP uses UDP + custom reliability.
        *   **Connections:** FTP uses 2 connections; TFTP uses 1.
        *   **Features:** FTP has many commands; TFTP only reads/writes files.

---

## **L05_pthreads_2up.pdf – Pthreads Tutorial**

**===== Page 1-3 =====**
*   **Topic:** The Unix Process Model and `fork()`.
*   **Notes:**
    *   Unix is multi-tasking; concurrency is achieved via **processes**.
    *   `fork()` creates a **duplicate copy** of the calling process (the **child**). The only difference is the return value of `fork()` (0 in child, child's PID in parent).
    *   Processes have **separate, independent address spaces**, providing memory protection.

**===== Page 4 =====**
*   **Topic:** Issues with Processes and Introduction to Threads.
*   **Notes:**
    *   **Disadvantages of IPC:** High context-switch cost, slow synchronization, limits on number of efficient processes.
    *   **Threads (Lightweight Processes):** Share the **same address space** within a process. Scheduled by the OS or user-level library. More efficient for concurrent tasks within the same application.
    *   **POSIX Threads (pthreads):** The standard API for threading.

**===== Page 5-7 =====**
*   **Topic:** Motivations for Using Threads.
*   **Notes:**
    *   **Blocking I/O:** Instead of complex async I/O, use a separate thread for each blocking operation. Simplifies code and improves responsiveness.
    *   **Multiple CPUs/Cores:** Threads can run in parallel on different cores, speeding up compute-bound tasks.
    *   **Responsive User Interfaces:** Separate UI thread from long-running "engine" threads.
    *   **Application Servers:** Handle multiple clients concurrently more efficiently than `fork()`-based servers, especially when sharing large caches.

**===== Page 7-8 =====**
*   **Topic:** Data Races.
*   **Notes:**
    *   **Problem:** Threads share memory. Non-atomic operations (read-modify-write) can be **interleaved** between threads, leading to **corrupted data** and **non-deterministic bugs**.
    *   **Example:** Two threads incrementing/decrementing a shared variable `data` without synchronization can produce wrong results.
    *   **Solution:** Use **synchronization primitives** (mutexes, atomic operations) to protect shared data access.

**===== Page 9-10 =====**
*   **Topic:** Thread Creation and Termination.
*   **Notes:**
    *   `pthread_create()`: Creates a new thread. Takes a function pointer (`thread_function`) and a single `void*` argument.
    *   `pthread_exit()`: Explicitly terminates the calling thread. The return value from the thread function serves as the exit status.
    *   `pthread_join()`: Allows one thread to wait for another to terminate and retrieve its exit status.
    *   `pthread_self()`: Gets the calling thread's own ID.
    *   `pthread_equal()`: Compares two thread IDs.

**===== Page 11-12 =====**
*   **Topic:** Mutexes (Mutual Exclusion).
*   **Notes:**
    *   **Mutex:** A lock that ensures only one thread can enter a **critical section** at a time.
    *   **Operations:** `lock()`, `trylock()`, `unlock()`.
    *   **Initialization/Destruction:** `pthread_mutex_init()`, `pthread_mutex_destroy()`.
    *   **Usage:** Wrap accesses to shared data with `lock()` and `unlock()` calls. If a thread tries to lock an already-locked mutex, it **blocks** until the mutex is unlocked.

**===== Page 13 =====**
*   **Topic:** Example of Fixing a Data Race with a Mutex.
*   **Notes:**
    *   Demonstrates how using a mutex around the read-modify-write operations on shared `data` serializes access, preventing interleaving and ensuring correctness.

**===== Page 13-15 =====**
*   **Topic:** Condition Variables.
*   **Notes:**
    *   **Purpose:** Allow a thread to **wait** for a specific **condition** to become true (e.g., "buffer not empty"), which is signaled by another thread.
    *   **Key Function:** `pthread_cond_wait(cond, mutex)`. **Crucially**, it **atomically releases the mutex** and blocks on the condition variable. When signaled, it re-acquires the mutex before returning.
    *   **Signaling:** `pthread_cond_signal()` wakes **one** waiting thread. `pthread_cond_broadcast()` wakes **all** waiting threads.
    *   **Always re-test the condition in a loop after `wait()` returns!** Reasons: **spurious wakeups**, **intercepted wakeups**, **lost wakeups**.

**===== Page 16 =====**
*   **Topic:** Condition Variables with Timeout and Semaphores.
*   **Notes:**
    *   `pthread_cond_timedwait()`: Like `wait()`, but with a timeout (absolute time). Returns `ETIMEDOUT` if the timeout expires.
    *   **Semaphores:** A more general synchronization primitive than mutexes. Initialized with a **count**.
    *   **Operations:** `sem_wait()` (decrements count, blocks if count is 0), `sem_post()` (increments count, wakes a waiting thread if any).
    *   **Uses:** Can be used for **mutual exclusion** (binary semaphore, count=1) or **scheduling/ordering** (e.g., Thread 2 waits for Thread 1 to `post` a semaphore initialized to 0).

**===== Page 17 =====**
*   **Topic:** Semaphore Types and Management.
*   **Notes:**
    *   **Named Semaphores:** Have a filesystem name (`/semaphore`), are **persistent**, and can be shared between **unrelated processes**. Use `sem_open()`, `sem_close()`, `sem_unlink()`.
    *   **Unnamed Semaphores:** Exist only in memory, can be shared between **threads** or related processes (via shared memory). Use `sem_init()`, `sem_destroy()`.

---
**Key Takeaway:** **L04** teaches you about application-layer protocols (TFTP/UDP, FTP/TCP) and their design trade-offs (simplicity vs. features). **L05** teaches you the fundamental tools (threads, mutexes, condition variables, semaphores) to write concurrent, efficient, and correct network servers and clients. These concepts are deeply interconnected in systems programming.

Here are detailed study notes for each slide from **L04_tftp_2up.pdf** and **L05_pthreads_2up.pdf**:

---

Of course. Here are detailed study notes for each slide, summarized in English and organized by file.

---

## **L06_prodcons_2up.pdf - Producer-Consumer & Synchronization**

**===== Page 1 =====**
*   **Topic:** Introduction to the Producer-Consumer Problem.
*   **Notes:**
    *   Main thread creates producer and consumer threads.
    *   Threads communicate via a **shared FIFO buffer**.
    *   Key problems to solve: **Data Races** (need mutual exclusion), **Deadlocks**, and **Busy Waiting**.

**===== Page 2 =====**
*   **Topic:** Basic code structure without synchronization.
*   **Notes:**
    *   Shows shared global variables: `buffer[]`, `write_ptr`, `read_ptr`, `num`.
    *   `main()` creates producer and consumer threads using `pthread_create()` and waits for them with `pthread_join()`.
    *   This initial code is **incorrect**—it has race conditions on `num`.

**===== Page 3 =====**
*   **Topic:** Naïve Producer and Consumer implementation.
*   **Notes:**
    *   **Producer:** Loops, checks for overflow, uses a `while (num == BUF_SIZE)` **busy-wait** loop if full, then inserts.
    *   **Consumer:** Loops, checks for underflow, uses a `while (num == 0)` **busy-wait** loop if empty, then removes.
    *   **Major Flaws:** Busy-wasting CPU, race condition on `num` between check and modification.

**===== Page 4 =====**
*   **Topic:** Adding a Mutex to fix the data race.
*   **Notes:**
    *   A global mutex `m` is initialized with `PTHREAD_MUTEX_INITIALIZER`.
    *   Producer locks mutex (`pthread_mutex_lock`) before checking `num` and performing insertion.
    *   **Problem:** The `while` busy-wait loop is now **inside the critical section**. This causes **deadlock** because the consumer can never acquire the mutex to free up space.

**===== Page 5 =====**
*   **Topic:** Fixing busy wait with Condition Variables.
*   **Notes:**
    *   Introduces two condition variables: `c_cons` (consumer waits) and `c_prod` (producer waits).
    *   The mutex protects state; condition variables are used to wait for a change in state (`num`).
    *   Shows the flawed consumer code with mutex (still causing deadlock).

**===== Page 6 =====**
*   **Topic:** Correct Producer-Consumer with Mutex & Condition Variables.
*   **Notes:**
    *   **Correct Pattern:**
        1.  Lock mutex.
        2.  `while` (condition_to_wait) { `pthread_cond_wait(&cond, &mutex);` }
        3.  Modify buffer (produce/consume).
        4.  Unlock mutex.
        5.  Signal the other thread (`pthread_cond_signal`).
    *   Producer waits on `c_prod` if buffer is full. Consumer waits on `c_cons` if buffer is empty.
    *   **`pthread_cond_wait`** atomically releases the mutex and puts the thread to sleep, re-acquiring the mutex upon waking.

**===== Page 7 & 8 =====**
*   **Topic:** Producer-Consumer implemented with Semaphores.
*   **Notes:**
    *   **Three semaphores:**
        *   `empty`: Counts empty slots (initialized to `BUF_SIZE`).
        *   `full`: Counts full slots (initialized to `0`).
        *   `mutex`: Binary semaphore for mutual exclusion (initialized to `1`).
    *   **Producer:** `sem_wait(empty) -> sem_wait(mutex) -> produce -> sem_post(mutex) -> sem_post(full)`
    *   **Consumer:** `sem_wait(full) -> sem_wait(mutex) -> consume -> sem_post(mutex) -> sem_post(empty)`
    *   Semaphore solution elegantly manages buffer slots and mutual exclusion.

**===== Page 9 =====**
*   **Topic:** Read/Write Locks.
*   **Notes:**
    *   Allow **multiple concurrent readers** OR a **single writer**.
    *   Useful for data that is read frequently but written infrequently (e.g., a cache).
    *   Can be implemented with a mutex, a condition variable for readers, and one for writers.
    *   Policies: Can be reader-preference (higher concurrency) or writer-preference (risk of reader starvation).

**===== Page 10 =====**
*   **Topic:** Semaphore vs. Mutex.
*   **Notes:**
    *   **Mutex:** Has **ownership**. The locking thread must be the one to unlock it. Useful for protecting critical sections.
    *   **Semaphore:** Has **no ownership concept**. Any thread can `post` (V) a semaphore that another thread is waiting on. It's a general signaling/counting mechanism.
    *   Because of ownership, mutexes enable priority inheritance (helps avoid priority inversion) and are easier to debug for deadlocks.

---

## **L07_threadsafety_2up.pdf - Thread Safety & Pitfalls**

**===== Page 1 =====**
*   **Topic:** Purpose of Threads.
*   **Notes:**
    *   Enable concurrency to **improve performance**.
    *   **Reduce latency** (parallel algorithms), **overlap latency** (do work while waiting), and **improve throughput** (handle multiple requests).
    *   Utilize multiple CPU cores effectively.

**===== Page 2 =====**
*   **Topic:** Common Threading Pitfalls.
*   **Notes:**
    *   **Race Conditions:** Non-deterministic bugs due to unsynchronized access to shared data.
    *   **Deadlock:** Circular waiting for resources (e.g., locks). Prevention: **consistent lock ordering**, timeouts.
    *   **Thread Safety:** A function is thread-safe if it can be called from multiple threads concurrently without issues.
    *   **Four Classes of Thread-Unsafe Functions:**
        1.  No protection of shared variables.
        2.  Functions with persistent static state across calls.
        3.  Functions returning a pointer to a static variable.
        4.  Functions that call other thread-unsafe functions.

**===== Page 3 =====**
*   **Topic:** Class 1 & 2 Thread-Unsafe Functions.
*   **Notes:**
    *   **Class 1 (Unprotected Shared Vars):** Fix with synchronization primitives (mutex, semaphore). Cost: overhead and potential contention.
    *   **Class 2 (Persistent State):** Example: `rand()`, `strtok()`. They use hidden `static` variables to remember state between calls.
    *   **Fix for Class 2:** Rewrite so the caller passes all necessary state as arguments (e.g., use `rand_r()` with a seed pointer).

**===== Page 4 =====**
*   **Topic:** Class 3 Thread-Unsafe Functions & Fixes.
*   **Notes:**
    *   **Class 3 (Returns Ptr to Static):** Example: `gethostbyname()`. Returns a pointer to an internal static struct, which will be overwritten by the next call.
    *   **Fix 3a:** Change API so caller allocates and passes a struct. (Breaks compatibility).
    *   **Fix 3b (Lock-and-Copy):** Create a wrapper function. Lock a mutex, call the unsafe function, copy the result to newly allocated memory, unlock, return the copy. Caller must `free()`.

**===== Page 5 =====**
*   **Topic:** Reentrancy and Thread-Safe Libraries.
*   **Notes:**
    *   **Reentrant Function:** A stricter form of thread-safety. It uses **no shared/static data at all**, only arguments and local variables. All reentrant functions are thread-safe, but not all thread-safe functions are reentrant.
    *   Many standard C lib functions are thread-safe (e.g., `malloc`, `printf`).
    *   **Exceptions:** Know the common unsafe ones: `strtok`, `system`, `strerror`. Use their `_r` (reentrant) versions when available (e.g., `strtok_r`, `localtime_r`).

**===== Page 6 =====**
*   **Topic:** Thread Bugs and Summary.
*   **Notes:**
    *   **Deadlock:** Classic example = Dining Philosophers. Solution: hierarchical locking.
    *   **Priority Inversion:** A medium-priority thread can block a high-priority thread if a low-priority thread holds a needed lock. Solved via priority inheritance protocols.
    *   **Threads Summary:** Lightweight compared to processes. Easy data sharing (through global memory) is both their biggest advantage and biggest risk (races, deadlocks). Requires careful synchronization.

---

## **L08_clientserver_2up.pdf - Concurrent Servers & Signals**

**===== Page 1-2 =====**
*   **Topic:** Concurrent Servers using `fork()`.
*   **Notes:**
    *   Simple model: Main server `accept()`s a connection, then `fork()`s a child process to handle that client.
    *   `fork()` creates a duplicate process. Returns **PID of child to parent, 0 to child**. File descriptors are **shared/duplicated**.

**===== Page 3-4 =====**
*   **Topic:** The `exec()` Family of Functions.
*   **Notes:**
    *   `exec()` replaces the current process's memory image with a new program. **PID does not change**.
    *   Six variants differ in: how the program is specified (path vs. filename using `PATH`), how arguments are passed (list `l` vs. vector `v`), and how the environment is passed.
    *   `fork()` + `exec()` is the classic way to run a new program.

**===== Page 5-6 =====**
*   **Topic:** Concurrent Server Code Structure.
*   **Notes:**
    *   Standard pattern: Infinite loop calling `accept()`. After `accept()` returns a connected descriptor (`confd`), call `fork()`.
    *   **Child Process:** Closes the listening socket, handles the client using `confd`, then exits.
    *   **Parent Process:** Closes the connected socket (`confd`) and loops back to `accept()`. The parent's close of `confd` does not terminate the connection because the child has its own copy.

**===== Page 7-9 =====**
*   **Topic:** Introduction to Signals.
*   **Notes:**
    *   Signals are **asynchronous software interrupts**.
    *   Can be sent by kernel (e.g., `SIGCHLD` on child termination) or by processes.
    *   Three dispositions: Catch (install a handler), Ignore (`SIG_IGN`), or Default (`SIG_DFL`).
    *   **Key Signal Semantics:** Handlers persist, signals are blocked while their handler runs, and by default, **signals are not queued** (multiple occurrences may be delivered as one).

**===== Page 10 =====**
*   **Topic:** Signal Masks and Interrupted System Calls.
*   **Notes:**
    *   `sigprocmask()` can block/unblock a set of signals.
    *   **Slow System Calls:** Calls that can block indefinitely (e.g., `accept`, `read`, `write`).
    *   If a signal is caught while in a slow call, the call can return an error with `errno = EINTR`. **Robust code must handle this** and typically restart the call.

**===== Page 11-14 =====**
*   **Topic:** Handling `SIGCHLD` and Zombies.
*   **Notes:**
    *   **Zombie:** A terminated child process whose exit status hasn't been read by its parent (`wait()`). Consumes kernel resources.
    *   **Must catch `SIGCHLD`** in concurrent servers to reap zombies.
    *   **Problem:** Multiple children can terminate simultaneously, but standard signals are not queued. A simple `signal(SIGCHLD, handler)` with `wait()` inside may miss some children, leaving zombies.
    *   **Solution:** Use `waitpid()` with the `WNOHANG` option in a loop inside the handler. This reaps **all** terminated children.

**===== Page 16-18 =====**
*   **Topic:** Client-Server Connection Aborts and Termination.
*   **Notes:**
    *   **Connection Abort before `accept()`:** Client can send RST after 3-way handshake. `accept()` may return an error (`ECONNABORTED`). Server should ignore and call `accept()` again.
    *   **Server Process Termination:** If the server child dies, the client will receive **FIN** on its socket. A subsequent `read()` will return `EOF` (0), indicating the server closed the connection.
    *   **`SIGPIPE` Signal:** If a process writes to a socket that has received an RST, the kernel sends `SIGPIPE` (default: terminate). If ignored, the `write()` call returns with `EPIPE`.

**===== Page 19 =====**
*   **Topic:** Example of `SIGPIPE` generation.
*   **Notes:**
    *   Demonstrates code that deliberately writes to a socket after the peer has reset, triggering `SIGPIPE`.

**===== Page 1-3 =====**
*   **Topic:** The Unix Process Model and `fork()`.
*   **Notes:**
    *   Unix is multi-tasking; concurrency is achieved via **processes**.
    *   `fork()` creates a **duplicate copy** of the calling process (the **child**). The only difference is the return value of `fork()` (0 in child, child's PID in parent).
    *   Processes have **separate, independent address spaces**, providing memory protection.

**===== Page 4 =====**
*   **Topic:** Issues with Processes and Introduction to Threads.
*   **Notes:**
    *   **Disadvantages of IPC:** High context-switch cost, slow synchronization, limits on number of efficient processes.
    *   **Threads (Lightweight Processes):** Share the **same address space** within a process. Scheduled by the OS or user-level library. More efficient for concurrent tasks within the same application.
    *   **POSIX Threads (pthreads):** The standard API for threading.

**===== Page 5-7 =====**
*   **Topic:** Motivations for Using Threads.
*   **Notes:**
    *   **Blocking I/O:** Instead of complex async I/O, use a separate thread for each blocking operation. Simplifies code and improves responsiveness.
    *   **Multiple CPUs/Cores:** Threads can run in parallel on different cores, speeding up compute-bound tasks.
    *   **Responsive User Interfaces:** Separate UI thread from long-running "engine" threads.
    *   **Application Servers:** Handle multiple clients concurrently more efficiently than `fork()`-based servers, especially when sharing large caches.

**===== Page 7-8 =====**
*   **Topic:** Data Races.
*   **Notes:**
    *   **Problem:** Threads share memory. Non-atomic operations (read-modify-write) can be **interleaved** between threads, leading to **corrupted data** and **non-deterministic bugs**.
    *   **Example:** Two threads incrementing/decrementing a shared variable `data` without synchronization can produce wrong results.
    *   **Solution:** Use **synchronization primitives** (mutexes, atomic operations) to protect shared data access.

**===== Page 9-10 =====**
*   **Topic:** Thread Creation and Termination.
*   **Notes:**
    *   `pthread_create()`: Creates a new thread. Takes a function pointer (`thread_function`) and a single `void*` argument.
    *   `pthread_exit()`: Explicitly terminates the calling thread. The return value from the thread function serves as the exit status.
    *   `pthread_join()`: Allows one thread to wait for another to terminate and retrieve its exit status.
    *   `pthread_self()`: Gets the calling thread's own ID.
    *   `pthread_equal()`: Compares two thread IDs.

**===== Page 11-12 =====**
*   **Topic:** Mutexes (Mutual Exclusion).
*   **Notes:**
    *   **Mutex:** A lock that ensures only one thread can enter a **critical section** at a time.
    *   **Operations:** `lock()`, `trylock()`, `unlock()`.
    *   **Initialization/Destruction:** `pthread_mutex_init()`, `pthread_mutex_destroy()`.
    *   **Usage:** Wrap accesses to shared data with `lock()` and `unlock()` calls. If a thread tries to lock an already-locked mutex, it **blocks** until the mutex is unlocked.

**===== Page 13 =====**
*   **Topic:** Example of Fixing a Data Race with a Mutex.
*   **Notes:**
    *   Demonstrates how using a mutex around the read-modify-write operations on shared `data` serializes access, preventing interleaving and ensuring correctness.

**===== Page 13-15 =====**
*   **Topic:** Condition Variables.
*   **Notes:**
    *   **Purpose:** Allow a thread to **wait** for a specific **condition** to become true (e.g., "buffer not empty"), which is signaled by another thread.
    *   **Key Function:** `pthread_cond_wait(cond, mutex)`. **Crucially**, it **atomically releases the mutex** and blocks on the condition variable. When signaled, it re-acquires the mutex before returning.
    *   **Signaling:** `pthread_cond_signal()` wakes **one** waiting thread. `pthread_cond_broadcast()` wakes **all** waiting threads.
    *   **Always re-test the condition in a loop after `wait()` returns!** Reasons: **spurious wakeups**, **intercepted wakeups**, **lost wakeups**.

**===== Page 16 =====**
*   **Topic:** Condition Variables with Timeout and Semaphores.
*   **Notes:**
    *   `pthread_cond_timedwait()`: Like `wait()`, but with a timeout (absolute time). Returns `ETIMEDOUT` if the timeout expires.
    *   **Semaphores:** A more general synchronization primitive than mutexes. Initialized with a **count**.
    *   **Operations:** `sem_wait()` (decrements count, blocks if count is 0), `sem_post()` (increments count, wakes a waiting thread if any).
    *   **Uses:** Can be used for **mutual exclusion** (binary semaphore, count=1) or **scheduling/ordering** (e.g., Thread 2 waits for Thread 1 to `post` a semaphore initialized to 0).

**===== Page 17 =====**
*   **Topic:** Semaphore Types and Management.
*   **Notes:**
    *   **Named Semaphores:** Have a filesystem name (`/semaphore`), are **persistent**, and can be shared between **unrelated processes**. Use `sem_open()`, `sem_close()`, `sem_unlink()`.
    *   **Unnamed Semaphores:** Exist only in memory, can be shared between **threads** or related processes (via shared memory). Use `sem_init()`, `sem_destroy()`.

---
**Key Takeaway:** **L04** teaches you about application-layer protocols (TFTP/UDP, FTP/TCP) and their design trade-offs (simplicity vs. features). **L05** teaches you the fundamental tools (threads, mutexes, condition variables, semaphores) to write concurrent, efficient, and correct network servers and clients. These concepts are deeply interconnected in systems programming.