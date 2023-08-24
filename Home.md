PROCEDURE -

Use the provided pcap file (Arp) to answer the following questions.

1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.

a. What is the 48-bit Ethernet address of your computer?

![1a](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/f8347996-9ab4-4de2-b043-41d2a5f722cf)




The 48 bit ethernet address of the source computer is 00:d0:59:a9:3d:68.


b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its Ethernet address?

![1b1](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/6d28ba8c-0af6-49e3-8a0a-5df14dac2be3)

The 48 bit destination address in the Ethernet frame is 00:06:25:da:af:73 which is the address of the router/gateway.


![1b2](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/387ec4e3-831b-4fa6-b6a0-b85411206fc9)

No this is the address of the router/gateway to which the source computer is sending the request.From there it gets transferred to the destination computer.


c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to

![1c](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/ca19a1f7-99cb-457d-a73a-2e19e98496d0)

The hex value of the 2 byte frame field is 0x0800 . It corresponds to IPV4 protocol.


2. Answer the following questions based on the contents of the Ethernet frame containing the first byte of the HTTP response message.

a. What is the value of the Ethernet source address?

![2a](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/944eb429-e471-4f31-8717-17592b8ec59f)

The value of ethernet source address in reply packet is 00:06:25:da:af:73

b. What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?

![2b](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/e505589b-cc62-48a8-ae92-a6b77ea50b6c)

The Ethernet address of destination in reply packet is 00:d0:59;a9:ed:68

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![2c](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/87b6071e-6e31-44a9-a069-4acff76406b3)

The hex value of the two byte frame field is 0x0800. It corresponds to IPV4 layer.


3. Answer the following questions based on the contents of the ARP Request packets.

a. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?

![2d](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/d174dbb9-70c2-4710-80b7-d931fe806586)

The address of

Source -> 00:d0:59:a9:3d:6d

Destination -> ff:ff:ff:ff:ff:ff


b. Give the hexadecimal value for the two-byte Ethernet Frame type field.

![3b](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/c68ecacc-dc4d-4109-8e2f-5a3e1bd983ee)

The hex value of the two byte field is 0x0806


c. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![3c](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/bf590380-136f-4b01-994f-9153360ac647)


On clicking the OPCODE field we get to see the hex values 20-21. On clicking the hex values we see that the OPCODE field begins at 20 th field.


d. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?

![3c](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/d765df5f-0e88-4edf-8ac4-3e385a867406)


e. Does the ARP message contain the IP address of the sender?

![3e](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/a98f1fab-4ec3-4dda-b2ba-ca4c395799e5)

Yes it contains the sender IP address .


f. Where in the ARP request does the “question” appear – the Ethernet address of the machine whose corresponding IP address is being queried?

![3f](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/9477222a-bfb9-49e1-83e0-5ea2c1cfe0cf)

From the above we can see that the request where the sender asks which system has the IP address 192.168.1.1.



4. Answer the following questions based on the contents of the ARP Reply packets.

a. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![4a](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/fa75f256-2207-471e-b692-da02585584a7)

It begins at 20-21 st field.


b.What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?

![4b](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/fb7e7d43-a82c-4ffb-93cc-87e854eff713)

The value of the OPCODE field within the arp payload in response packet is 2.



c. Where in the ARP message does the “answer” to the earlier ARP request appear – the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?

![4c](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/25fbf651-56bb-4e94-bd30-fd809d831f92)

We can confirm that this packet contains the answer since it contains both the sender and reveiver’s MAC address along with their IP address.



d. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?

![4d](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/3ce12579-3f09-4a77-8ece-b8d65ec76c8b)

The hex value of the source address is 00 06 25 da af 73.

![4d2](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/e8033a9f-d3a8-4aa8-b235-16d7f0f15ecc)

The value of the destination address is 00 d0 59 a9 3d 68.



e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace.

![4e](https://github.com/sabu4947/IP-Lab-Assignment-5---Analysing-ARP-request-and-response-using-wireshark/assets/54542719/09c39ae9-91e3-4fb5-aaf2-e4e168c95eaf)

There is no response for the second ARP request packet because ARP request packet is a broadcast message and the arp response is unicast . So the system which has the ip that is queried by the server will send a unicast response packet back to the router. 
So since the traffic is captured from this system which has the ip .105,we are not able to see the reply arp packet which is sent back.













