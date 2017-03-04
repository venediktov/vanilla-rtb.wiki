One possibility is to have NGINX as a load-balancer for HTTP requests , in this case Host1 and Host2 are running our main stack and Host3 ( picked up as arbitrary)  is listening for Win/Loss notifications by pairing HTTP-handler with Communicator. Communicator delivers UDP-broadcast to every host on the network and collects ack basically UDP becomes R-UDP. The matching of the Win is done by each host, or ignored if it does not match uuid.


[[images/vanilla-rtb-multibidder-communicator.png]]

<img src=https://raw.githubusercontent.com/wiki/venediktov/vanilla-rtb/images/vanilla-rtb-multibidder-communicator.png width=1600 height=400 />