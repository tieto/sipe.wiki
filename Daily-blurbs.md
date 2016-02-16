### 2016-02-16
* Trying to figure out the missing relay candidate issue knees deep in libnice. It seems libnice doesn't take into account that there can be multiple allocate requests to the same TURN server (for instance when you have multiple local host IPs - and if you use VPN or have some virtual machines you most probably have). As soon as first relay candidate pair is discovered, further allocate responses start being treated as having RFC4571 framing, their headers get removed and thus they are not recognized and thrown off.

  Wrote a fix, need to better test it tomorrow.

* Turns out nice_socket_is_base_of() was wrong all along. The fact that it worked until I tried to use it in a different context makes me a tad uneasy. Features that need TCP (filetransfer, appshare) will need a through testing after both libnice fixes (missing relay and is_base_of) are in place.
* Contemplating about replacing xfreerdp with Remmina, which would give scaling and scrollbars to the remote display window with likely little effort.

### 2016-02-15
* Sipe upstream
	- fix dnsquery memory leak
	- fix build on hppa architecture (as reported from Debian)
* Updated PPA pidgin 3.x package to latest upstream hg default branch
* Started investigating missing TCP TURN relay candidate issue.

  Often there are only host TCP candidates present in Sipe SDP media negotiation. This makes desktop shares and file transfers impossible when clients can't establish a direct connection (e.g. intranet/internet scenario with edge server; also appears in Ove's debug logs).

  Why no relay candidates are gathered is still uncertain, same as why it doesn't happen every time (suspect a bug/incomplete implementation in libnice). Relay server IP and port detection is correct, pseudo-SSL TCP connection succeeds and initial exchange of port allocation requests happens as well. It must go wrong somewhere further down the line. [This article is useful to the topic.](http://blogs.technet.com/b/drrez/archive/2010/12/06/troubleshoot-stun-with-turn-in-office-communications-server-2007-r2.aspx)

  