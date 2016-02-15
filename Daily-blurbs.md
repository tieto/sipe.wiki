### 2016-02-15
* Sipe upstream
	- fix dnsquery memory leak
	- fix build on hppa architecture (as reported from Debian)
* Updated PPA pidgin 3.x package to latest upstream hg default branch
* Started investigating missing TCP TURN relay candidate issue.

  Often there are only host TCP candidates present in Sipe SDP media negotiation. This makes desktop shares and file transfers impossible when clients can't establish a direct connection (e.g. intranet/internet scenario with edge server; also appears in Ove's debug logs).

  Why no relay candidates are gathered is still uncertain, same as why it doesn't happen every time (suspect a bug/incomplete implementation in libnice). Relay server IP and port detection is correct, pseudo-SSL TCP connection succeeds and initial exchange of port allocation requests happens as well. It must go wrong somewhere further down the line. [This article is useful to the topic.](http://blogs.technet.com/b/drrez/archive/2010/12/06/troubleshoot-stun-with-turn-in-office-communications-server-2007-r2.aspx)

  