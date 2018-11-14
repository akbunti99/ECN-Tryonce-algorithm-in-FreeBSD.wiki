## 1.ECN TO ECN+
To make TCP syn/ack packet ECN capable, We have to set ECT codepoint of IP header to 1.
Above change was made in the ** ../sys/netinet/tcp_syncache.c ** file
     
 change was made at above mentioned file at line 1695:

      if (sc->sc_flags & SCF_ECN) 
                     {
			ip->ip_tos |= IPTOS_ECN_ECT0;			/* Enable ECT0 in IP header */
 			TCPSTAT_INC(tcps_ecn_ect0);
                     }               
## 2.implementation of ecn+/tryonce

* A chunk of code was added to ** ../sys/netinet/tcp_output.c ** at line 1697.

               /* If client has already sent a SYN and the server has to send SYN-ACK in reply while it is in LISTEN state 
                                                                                              */
	        if (tp->t_state == TCPS_SYN_RECEIVED && V_tcp_do_ecn == 1) {   
		flags |= TH_ECE;				/* Send ECE=1 and CWR=0 in TCP header with SYN-ACK */
 		ip->ip_tos |= IPTOS_ECN_ECT0;			/* Enable ECT0 in IP header */
 		TCPSTAT_INC(tcps_ecn_ect0);			/* Update the TCPSTAT */
	            }

* A chunk of code was added to handle echo flag and ack in  ** ../sys/netinet/tcp_input.c ** at line 1075.
                  
                      if(TH_ACK && TH_SYN && IPTOS_ECN_CE)
			TH_ECNECHO = 1;  /* for syn|ack */
			
			if(TH_ACK && TH_ECNECHO)
			         tp->snd_cwnd = maxseg;   /*reducing the window segment*/
				*outer &= ~IPTOS_ECN_MASK;  /* not ect */