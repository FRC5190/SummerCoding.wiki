Transmission Packet:
The meta packet that is the basic unit of communication. It contains datagram, which are the data/command/state that are transmitted

Structure:
`
1 B                 2 B
+-------------------+------------------------+
|Message Type       |Message Length          |
+-------------------+------------------------+
|                 Datagram                   |
+--------------------------------------------+
`