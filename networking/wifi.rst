802.11 WiFi
===========

In this document we will study the basics of Wireless communication, using the
802.11 standard (WiFi), with an emphasis on the physical aspect of the
communication.

Types of Wireless LANs
----------------------

It is possible to configure WLANs into different architectures, depending on the
requirements of the system. The physical architectures include the following:

* *Ad hoc*: only require 802.11 client radios in the client devices that connect
  to the network. Because there is no access point or WLAN controller and the
  stations are within range of each other, data transmitted by a particular
  source station travels directly to the applicable destination station. It
  makes peer-to-peer networks easy to set up and take down. This is especially
  useful in public-safety and search-and-rescue applications. The first active
  ad hoc station (802.11-equipped client device set to ad hoc mode) establishes
  an IBSS and starts sending beacon frames, which are needed to announce the
  presence of the ad hoc network and maintain synchronization among the
  stations. Each station that joins the ad hoc network must send a beacon
  periodically if it does not head a beacon from another station within a short
  random delay period after the beacon is supposed to be sent. After receiving a
  beacon, each station updates its local internal clock with the timestamp found
  in the beacon frame. This ensures that all stations can perform operations,
  such as beacon transmissions and power management functions, at the same time.

* *Infrastructure*: used by most companies, public hotspots, and homeowners,
  infrastructure WLANs offer a means to extend a wired network. Each access
  point forms a radio cell, also called a basic service set (BSS), which enables
  wireless users located withing the cell to connect to the access point. This
  allows users to communicate with other wireless users, as well as with servers
  and network applications connecting to the distribution system (physically
  connected via an ethernet switch, for example). Each access point in the
  infrastructure WLAN broadcasts beacon frames, which identify the presence of
  the WLAN and synchronized various events, such as 802.11 power management. If
  a company installs access points with overlapping radio cells, then users can
  roam throughout the facility without any noticeable loos of connectivity: the
  radio card within the user's mobile device will automatically re-associate
  with access points having stronger signals. Data transmission from one user to
  another must travel through an access point. In addition to overlapping cells,
  the 802.11 standard also supports collocated (one cell physically inside
  another) and disjoined radio called (completely physically separate cells).

* *Mesh*: use mesh nodes, which are similar to access points, except that mesh
  nodes connect to each other wirelessly rather than via Ethernet. Thus, mesh
  networks avoid the need for Ethernet connections. You can install them just
  about anywhere, as long as electrical power is available. Client devices
  connect to a mesh node similar to the method used for connection to an access
  point in an infrastructure network. Each mesh node implements a routing
  protocol that routes packets between client devices and wired connections to
  the Internet and services. A mesh network offers multiple paths from source to
  destination, and intelligent routing algorithms allow each node to make a
  decision on which path to forward packets through the networks to improve
  performance. If the link between a pair of nodes along one of the paths is
  congested, for example, then the algorithms establish another path that avoids
  the congested link. Also, if a node goes down, an alternate route is chosen
  based on the routing algorithms.
