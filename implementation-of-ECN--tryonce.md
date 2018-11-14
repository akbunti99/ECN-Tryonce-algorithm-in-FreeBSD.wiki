## ECN TO ECN+
To make TCP syn/ack packet ECN capable, We have to set ECT codepoint of IP header to 1.
Above change was made in the ../sys/netinet/tcp_syncache.c file.

Before change was made:

    if (sc->sc_flags & SCF_ECN) 
     {
           th->th_flags |= TH_ECE;
           TCPSTAT_INC(tcps_ecn_shs);
     }
After change was made:

      if (sc->sc_flags & SCF_ECN) 
          {
	th->th_flags |= TH_ECE;
	if (isipv6)
        ip6->ip6_flow |= htonl(IPTOS_ECN_ECT0 << 20);
	else
	ip->ip_tos |= IPTOS_ECN_ECT0;

	TCPSTAT_INC(tcps_ecn_shs);
                    }

## implementation of ecn+/tryonce