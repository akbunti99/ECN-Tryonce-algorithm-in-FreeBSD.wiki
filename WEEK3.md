**ECN set-up in ECN**

ECN negotiation happens during the TCP connection setup phase. The ECN-related bits are (i) ECN-Capable (ECT) and (ii) Congestion Experienced (ECN/CE) bits in the IP header, and (iii) ECN-Echo bit in the TCP header. The client first sets the ECN-Echo bit in the TCP header of a TCP SYN packet and sends this packet to the receiver. For a SYN packet, the ECN-Echo bit is defined not as a return indication of congestion, but instead as an indication that the sending TCP is ECN-capable. On receiving the TCP SYN packet, the server sets the ECN-Echo bit in the SYN-ACK packet’s TCP header, and sends this packet back to the client. When the client receives the above SYN ACK packet, the ECN capability is negotiated, and both endpoints start an ECN-capable transport by setting the ECT field in the IP header of data packets. 

Marking (instead of dropping) TCP SYN ACK packets, while leaving the treatment of the initial TCP SYN packet unchanged from current practice, can only improve performance without causing a threat for system security or stability. 
Using ECN in control packets approach raises several concerns. We should not set ECT field in TCP SYN packet because here are no guarantees that the other endpoint (web server in our scenario) is ECN- capable, or that it would be able to understand and react if the ECN/CE bits were set by a congested router.Also the ECT field in TCP SYN packets may be misused by malicious clients to improve the well-known TCP SYN attack.By setting the ECT bit in TCP SYN packet’s headers, a malicious client would be able to easily inject a large number of TCP SYN packets through a potentially congested ECN-enabled router. We can use ECN in the SYN+ACK .If ECN-Echo bit is set for a incoming packet and if the server is also ECN-capable, there are no obstacles to immediately applying ECN, and setting the ECT bit in the SYN ACK packet.The ”SYN ACK flood” attack would be greatly inefficient [not explained here] so there are no security issues too.

**Response to TCP SYN**

When server receives a TCP SYN with ECN Echo bit set we make the TCP SYN ACK packet ECN capable and set flags appropriately.

Scenario 1: No congestion experienced by the packets.
When a packet is received and the CE[Congestion Experienced] bit is 0. The TCP ACK packet [piggybacked with certain data] is sent ,this packet is made ECN capable.

Scenario : Congestion Experienced by the packet in the network.
When a TCP SYN ACK packet has the CE bit set. We reduce the Congestion Window and make a TCP ACK[piggybacked with certain data] and wait for 1 RTT and then send the packet into the network.

