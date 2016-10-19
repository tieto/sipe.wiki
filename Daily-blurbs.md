## 2016-10-19

If you're not feeling adventurous and instead of testing the very latest Pidgin and Sipe would prefer just infrequent verified updates, you can try new sipe-collab stable PPA.

Only fixes for serious bugs will go to the stable PPA, and new features will appear only after spending enough time in regular PPA, whose operation remains unchanged. Every release of a package into stable PPA will also have its release notes and a changelog, something we have been missing up to now.

Stable PPA is available only on Ubuntu 16.04 LTS.

If you already use sipe-collab PPA and would like to switch to stable, I recommend uninstalling your present packages and removing the original PPA from your repository list first:

```
sudo apt-get purge libnice10 pidgin-data remmina-common libwinpr2 gir1.2-gplugin-0.0 libgplugin0
sudo apt-add-repository --remove ppa:sipe-collab/ppa
```

Then you can proceed with adding the stable PPA and installing the packages again:

```
sudo apt-add-repository ppa:sipe-collab/stable
sudo apt-get update
sudo apt-get install pidgin-sipe pidgin
```

## 2016-06-13

A new package repository for Debian 8 (Jessie) is available since today on [openSUSE Build Service](https://build.opensuse.org/project/show/home:xhaakon:sipe). To add the repo as root:

```
wget -O- http://download.opensuse.org/repositories/home:/xhaakon:/sipe/Debian_8.0/Release.key | apt-key add -

echo "deb http://download.opensuse.org/repositories/home:/xhaakon:/sipe/Debian_8.0/ ./" > /etc/apt/sources.list.d/obs-sipe.list
```

and then

```
  apt-get update
  apt-get install pidgin pidgin-sipe
```

## 2016-05-10 and 11

Issues preventing screen sharing with Skype for Business should be solved, including previously mentioned backward compatibility break in libnice. Updated packages are just being built on Launchpad.

There is [#67](https://github.com/tieto/sipe/issues/67) which still remains open, but it happens only under known conditions when Pidgin is handing presenter role to SfB client. Thus, it shouldn't be too limiting in the meantime before fix is devised.

## 2016-05-09

* Analyzing media compatibility with Skype for Business (UCCAPI/16.0.4339.1000 OC/16.0.4351.1000)
	- calling
		- audio works both ways
		- Pidgin can see video from SfB, opposite direction still doesn't work
		- noticed that when SfB is the call initiator, its camera image sometimes freezes for the whole duration of the call
	- applicationsharing
		- sharing desktop from Pidgin works
		- SfB added new media stream which apparently contains the screencast as H264 video. Sipe has to ignore this stream in order to continue using RDP.
		- it appears SfB no longer supports legacy FINGERPRINT calculation using custom CRC lookup table as described in [\[MS-ICE2\] 3.1.4.8.2](https://msdn.microsoft.com/en-us/library/dd905851%28v=office.12%29.aspx); switch to ordinary CRC table needs to be implemented in libnice. This breaks backward compatibility with previous versions of libnice (and that means also Sipe and Pidgin). \[MS-ICE2\] describes a compatibility mode which is not yet implemented in libnice.

## 2016-04-22

* Sipe
	- [applicationsharing: handle EOF from RDP channel](https://github.com/tieto/sipe/commit/19bbb6fad50984ae6bfe95fdfc810fead6ade70e)

* Pidgin
	- [gtkmedia: use distinct icon for input volume](https://github.com/tieto/pidgin/commit/d385a62eca8f6ce99a9c40c19ee9795e9b7e3b13)

* GStreamer plugins base upstream
	- [ximagesink: generate reconfigure on window handle change](https://bugzilla.gnome.org/show_bug.cgi?id=765424)

## 2016-04-21

* Sipe upstream
	- [media: properly handle remote reject](http://repo.or.cz/siplcs.git/commit/4068db92b7cb0b781ca4e92f5fb033473e2931e7)
	- [filetransfer: fix rejection of outgoing file](http://repo.or.cz/siplcs.git/commit/09742f831a98f7f6f2ce75c0485ed4561ef15cb5)
	- [media: avoid superfluous "Call rejected" popups](http://repo.or.cz/siplcs.git/commit/a8d5395bff42e71f588b37b3b563c7ec02a596d4)

* Farstream upstream
	- [rtpbitrateadapter: should make no adaption by default](https://lists.freedesktop.org/archives/farstream-devel/2016-April/000077.html)

## 2016-04-19 and 20

* Pidgin upstream
	- [media: don't keep last sample reference on sinks](https://bitbucket.org/xhaakon/pidgin/commits/13807c51481035797ef5ed08f5236389b03ef155)
	- [media: switch source bin fakesink to PAUSED synchronously](https://bitbucket.org/xhaakon/pidgin/commits/e382df8b8ab4d0d2f6b18184bfaa2df0f6ab992e)
* Refurbished Voice/Video settings tab in Pidgin preferences has been deployed to sipe-collab PPA. It has a simplified interface with just a single 'Device' combo box for each audio/video input/output. If you have e.g. a USB headset in addition to your PC sound card or multiple webcams, you can now also select which device you want to use during the call. This functionality was previously lost with Pidgin's transition to GStreamer 1.0.

  The combo boxes are dynamic and should update automatically when new device is plugged in.

  Under the hood the settings tab employs GstDeviceMonitor to receive the available devices and detect when a device is added or removed.

## 2016-04-18

* Sipe upstream (filetransfer fixes)
	- [filetransfer: don't use ft_deallocate](http://repo.or.cz/siplcs.git/commit/a1bd12b6bdcf5d42729dba51900dcf03fc08ab55)
	- [filetransfer: remove ft_deallocate](http://repo.or.cz/siplcs.git/commit/d8f2c668a1011042af7226fc1845a68958ad5ae3)
	- [filetransfer: fix rejection of incoming file](http://repo.or.cz/siplcs.git/commit/bc64df44d1aa7870e1d493c40d9332e343d1bf15)

* Rework of Pidgin media device selection (continuation)

## 2016-04-12

* Fixed problem from yesterday with glimagesink always creating new output window
	- GStreamer upstream ticket https://bugzilla.gnome.org/show_bug.cgi?id=764947
	- deployed in PPA; should improve experience when running Sipe in a VM
* Began looking into output video quality issues and how to remove workarounds in Pidgin's media pipeline.

## 2016-04-11

* Pidgin upstream
	- [Fix purple_xfer_write() during do_transfer()](https://bitbucket.org/pidgin/main/pull-requests/37)
	- [Fix jabber password dialog infinite loop with SASL](https://bitbucket.org/pidgin/main/pull-requests/36)
* libnice upstream
	- [tcp-bsd: fix potential crashes after socket close](https://phabricator.freedesktop.org/D903)
* investigating issue with video rendering using glimagesink picked through autovideosink which causes weird behavior when Pidgin is running in QEMU VM.

## 2016-04-04

* Replied on review of my older [libnice patch](https://phabricator.freedesktop.org/D785), some minor refactoring was needed.
* Got in touch with company's responsible Lync support team, described our TURN problem. Somebody will look into the server logs.
* Was preparing outgoing FT Sipe patches for upstream inclusion.

## 2016-03-30

* Implementing [peer info exchange RTCP extension from MS-RTP](https://msdn.microsoft.com/en-us/library/gg132443%28v=office.12%29.aspx) discovered in Wireshark dumps. Sending that piece of information in our sender reports should order remote participants (like incoming RDP session) to use less bandwidth in order to comply with limitations on our relay-allocated TCP port.

## 2016-03-25 and 28

* Public holiday.

## 2016-03-22 to 24

* What we know about the TURN (Edge Server) data disconnections
	- it most probably has to do with bandwidth limitations imposed on the relay connections
	- only some relays actively drop the connections that overuse the bandwidth; if more servers are available in a single Lync deployment, it may be possible for the users to work around the issue by redirecting their traffic only to those that don't do the data accounting (a line in /etc/hosts may be enough, will have to test this in our network once Niklas creates a test conference in the federated company environ.)
	- by a combination of a value of BANDWIDTH parameter in TURN allocate request and active limiting of traffic on the Sipe client by means of token bucket algorithm I was able to get outgoing file transfer up to ~250KiB/s which seems to be similar to what speeds Lync client is able to achieve through the same relay. Application sharing is still a problem though, I think mainly because the sharing quality is set too high and thus also more bandwidth is needed. By simple fiddling with the settings I so far wasn't able to make FreeRDP use lower data rate.

* What can be done
	- extend libnice with a proper implementation of some algorithm for control of the traffic flow (token bucket, ...); this should allow file transfers through relays
	- expose BANDWIDTH parameter from TURN allocate response in libnice, farstream and Pidgin API so that the application is notified when TURN server wants to impose some bandwidth usage restrictions on the connection; we want to switch the token bucket algorithm on only when it's necessary, not during e.g. pc2pc desktop sharing.
	- no fix for desktop sharing is readily available so far. Users might be able to route their media traffic to a different server (needs testing).

## 2016-03-21

* Big update of PPA
	- Farstream
	- GPlugin
	- FreeRDP

  I have dropped patches which where applied upstream from their respective packages.

* Initial support for incoming video is now available in PPA Sipe.
	- absolutely needs the latest Farstream
	- only PC2PC calls were tested and supported so far.
	- picture quality is not stellar, but seems on par with Lync peer to peer video
	- there are still pending issues with Pidgin media pipeline. I had to remove several elements that were causing the media flow to hang, but I don't undertand why they started causing trouble.
	- OpenGL and VA-API outputs don't work very well; set "X Window System" or "X Window System (Xv)" in Voice/Video Pidgin preferences instead

* Pidgin upstream
	- [Re-enable ximagesink and xvimagesink video outputs](https://bitbucket.org/xhaakon/pidgin/commits/eacd3d5842fcf7f787fe0cab31f1e248c63a6b8c?at=default)
	- [Add videoconvert into test video pipeline](https://bitbucket.org/xhaakon/pidgin/commits/7ae670e19fb43902ed1f04f63e9a1512a15ff4a9?at=default)

### 2016-03-18

* Sipe upstream
	- [mime: fix parsing long multipart messages](http://repo.or.cz/siplcs.git/commit/8398ad0977532b2cf1949f1fb2cee54b148ea432)

* Pidgin upstream
	- [Factor out video widget creation into pidgin_create_video_widget()](https://hg.pidgin.im/pidgin/main/rev/e498a88e7c00)
	- [Fix XVideo rendering into GTK+ 3.0 GtkDialog](https://hg.pidgin.im/pidgin/main/rev/92bff33e5d0d)

* Debugging and cleanup of incoming video support in Sipe

### 2016-03-16 and 17

* Fix XVideo rendering in Pidgin 3

  In order to enable client shadow decorations, GtkDialog from GTK+ 3.0 uses ARGB visual which by default gets inherited by its child widgets. XVideo adaptors on the other hand often support just depth 24 and rendering video through xvimagesink onto a widget inside a GtkDialog then results in no visible output. The patch ensures the default system visual of the drawing area doesn't get overridden by the widget's parent.

### 2016-03-15

* Implemented MS-RTP VSR. Sipe sends the request and Lync starts sending video.
* Trouble with capability negotiation on codec bin pads; Pidgin GStreamer pipeline hangs; needs more investigation.

### 2016-03-14

* Incoming video - implementing MS-RTP Video Source Request (continuation)
* Trouble attaching host USB webcam into QEMU (libvirt) Windows 7 guest

  Solution:
	- VM USB controller model must be USB3
	- in the VM install [this driver](http://www.dell.com/support/home/us/en/19/Drivers/DriversDetails?driverId=36X7D)

### 2016-03-11

* Incoming video
	- assessment of Farstream and GStreamer source codes in order to find the best way to implement Video Source Request from [\[MS-RTP\]](https://msdn.microsoft.com/en-us/library/hh659630%28v=office.12%29.aspx). We'll subclass [FsRtpConference](https://www.freedesktop.org/software/farstream/apidoc/farstream-plugins/FsRtpConference.html) and connect to "on-sending-rtcp" signal of its internal RTP sessions. Inside the handler we can append extra application-specific RTCP messages.
	- preparations for Farstream update in the PPA once VSR is implemented.

### 2016-03-10

* Conference disconnections when traffic is routed via TURN relay

  Implemented couple of missing MS-TURN attributes in libnice, but to no avail. We found out the issue is not specific to application sharing and shows also during file transfers through a relay. This will allow us to capture network traffic from both sending and receiving side and its comparison may give us more clues as to what's wrong. Giving up for now and focusing on video; investigation will continue sometime next week.

### 2016-03-09

* Debugging conference desktop disconnects with Ove

  I think we've narrowed down the possible culprit to MS AV relay server. Pidgin connects to relay (usually port 443) and requests allocation of a port on that server which other parties then can use to communicate with our client. Conferencing server correctly discovers the route through the relay and starts using it for sending and receiving RDP data, however it seems the relay shortly after that shuts down the port we have allocated, making it seem to us that we're still connected and able to send data, but no RDP traffic is coming.

  This behavior probably applies only to certain versions of relay server software. We've tried some servers that are available in our companies and some are reliable and never drop the connection, whereas other would always disconnect us after a short while. There must be some new properties in MS-TURN protocol we're not using in Sipe which affect the lifetime of allocated server port. [\[MS-TURN\]](https://msdn.microsoft.com/en-us/library/dd905469%28v=office.12%29.aspx) describes some attributes I'm going to experiment with tomorrow, before finally moving to video.

### 2016-03-08

* libnice
	- fix NULL dereference in nice_socket_is_base_of() and nice_socket_is_reliable()
	- responded to upstream review of https://phabricator.freedesktop.org/D785
* Again looking at "appshare terminated with ms-diagnostics-public: 31"
	- found out it's possible to trigger the response by stopping Pidgin in debugger for a couple of seconds while remote desktop is being displayed, so the meaning of the message isn't probably anything more elaborate than "generic timeout"
	- Wireshark dump shows TCP connection is kept in established state all the time, Pidgin closes it with FIN only after BYE with "ms-diagnostic 31" is received from Lync server
	- conferencing server simply stops sending us RDP data at some point with no apparent reason; we still can send data to server through the open connection
	- TURN messages and TCP framing of RDP data looks correct, no noticeable data corruption during transfer which could cause that server stops talking to us

### 2016-03-07

* Re-iterate recent libnice patches with upstream maintainers
	- unfortunately how they modified my change doesn't fix the problem at all
	- I commented with even more thorough explanation, hopefully we'll finally come to an understanding this time
	- https://phabricator.freedesktop.org/D785

* Continued analysing Ove's conference disconnection problem from earlier
	- not much can be googled about ms-diagnostics-public: 31;reason="Call terminated on a mid-call media failure where one endpoint is of unknown type", happens sometimes with 3rd party media hardware but no solution was ever found but replacing that gadget.
	- Possible causes:
		- libnice writing garbage into output data stream (STUN message mixed into RDP data?)
		- libnice incorrectly extracting incoming RDP data from network frames (truncate/add extra bytes)
		- FreeRDP bug (likely not, protocol error would show in remmina log and our RDP client would disconnect first, which isn't the case)
		- RTCP messages not being sent?
		- probably has something to do with the fact TURN relays are involved (host-host connections don't disconnect like this).

### 2016-03-03
* Analyzing problem with audio connectivity to conferencing server in both inter- and intra-net
	- libnice behaving strangely again, RTP and RTCP components picking different routes; debugging and packet sniffing whole day
	- so far without conclusive result, will continue tomorrow.

### 2016-03-02

* Reviewed Bernhard's Freerdp2 Debian package; small fixes contributed as pull requests; complete FreeRDP update in PPA.
* Struggle with scheduling conference on customer server, wild test of a meeting across federated Lync environments, many crashes.

### 2016-03-01

* Fixed Ove's bug where it wasn't possible to connect to a conference call using a meeting link:
	- [conf: factor out extract_uri_from_html()](https://github.com/tieto/sipe/commit/6ecba186cc2dc96f801a41f82be8e7ff8e79aa61)
	- [conf: improve Lync focus URI search](https://github.com/tieto/sipe/commit/67b9a96d8fe969863845bb7d468cab657e99a5df)

* Updated official Debian pidgin-sipe package to 1.20.1; [waiting for sponsored upload](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=816367)

### 2016-02-29

* Pidgin pull requests:
	- [Pidgin hang on shutdown](https://bitbucket.org/pidgin/main/pull-requests/21)
	- [GNOME Keyring initialization failure](https://bitbucket.org/pidgin/main/pull-requests/22)

  Fixes are deployed in the PPA. Since GNOME Keyring integration is working now, users are advised to switch to this password store instead of Pidgin internal storage, which saves plaintext secrets in `~/.purple`. See Pidgin settings in Tools > Preferences > Password Storage.

* Analysis of conference connection failure due to invalid meeting link sent by Ove

  Turns out HTML document Sipe downloads from the Lync meeting URL not always contains required focus URI and Stefan has removed the fallback method which used to guess the focus URI from meeting URL, because it could fail with an error message which was unhelpful to the user. Still, it seems we may be able to download HTML from URL stored in `domainOwnerJoinLauncherUrl` JavaScript variable in the original document and find focus URI there. Implementation of the corresponding changes is in progress.

### 2016-02-26

* Analysis of hang and 100% CPU utilization on Pidgin shutdown
	- Gnome keyring plugin, which fails to initialize, is the culprit.
	- This buggy plugin subsequently exposes another bug in libpurple plugin system which sends Pidgin into infinite loop in `purple_plugin_unload()` when there's some plugin in failed state.
	- Design of the fix is in progress. PPA has a preliminary workaround applied, but it still doesn't handle the situation when Gnome keyring is installed and not enabled.
* Moving to an office on a different floor (2 hours).

### 2016-02-25

* Fixed occasional assert failure when opening remote desktop share.
	- Patches are eligible and prepared for Sipe upstream inclusion after a bit of testing in the PPA.
* Attempted to reproduce [Rick's Pidgin UI hang](https://github.com/tieto/sipe/issues/19#issuecomment-187872323) during audio+appshare conference call, but still to no avail. More logs requested.
* Synchronized freerdp2 PPA packages with updates from Bernhard.

### 2016-02-24

* Finished FreeRDP2 transition in sipe-collab PPA, fixed dependency issues between packages on update.
	- Sipe & Remmina now use a single set of FreeRDP libraries and we build our own Remmina (from the source code of [remmina-next](https://code.launchpad.net/~remmina-ppa-team/remmina-ppa/remmina-next)).
* Proposal for the separate FreeRDP shadow subsystem library [PR #3150](https://github.com/FreeRDP/FreeRDP/pull/3150) was merged upstream. pkg-config and header file changes are still being discussed.
* Fixed Pidgin UI freeze during desktop shares introduced in one of the recent commits
	- Rick still reports some problems, might show only during multiuser conferences. I'll have to test myself.
* Sync with Niklas.

### 2016-02-23

* Checked preliminary [FreeRDP 2.0 Debian package](https://github.com/bmiklautz/debian-freerdp2) by Miklautz
	- Pull requests fixing some discovered problems:
		- https://github.com/bmiklautz/debian-freerdp2/pull/1
		- https://github.com/bmiklautz/debian-freerdp2/pull/2
	- Turns out upstream has [decoupled shadow server core from subsystem implementations](https://github.com/FreeRDP/FreeRDP/pull/2871), unwittingly preventing us from linking libsipe.so to libfreerdp-shadow.so, because  required symbol X11_ShadowSubsystemEntry has moved directly into freerdp-shadow-cli binary. Thus, I have created a [pull request](https://github.com/FreeRDP/FreeRDP/pull/3150) asking to create a subsystem library we could link to.
	- Update of FreeRDP packages in PPA is still in progress.

### 2016-02-22
* Copied remmina-next packages into sipe-collab PPA
     - except version for Ubuntu Vivid which I'll have to rebuild because it's not available in remmina-next.
* Analysis and development of fixes for failed assertion in [Issue #19](https://github.com/tieto/sipe/issues/19#issuecomment-186200461)
     - to be tested and deployed tomorrow.
* Ove is testing 14.04 installation of Sipe + Remmina from sipe-collab.

### 2016-02-19
* Tested desktop sharing using Remmina with Ove into 14.04.

  There's a bug in Remmina which crops the contents of large desktops to the size of your screen (the rest of the image is visible only as black border on the right and the bottom). Fix exists upstream and there is PPA with prebuilt packages, so if you have this issue, `sudo add-apt-repository ppa:remmina-ppa-team/remmina-next` and install remmina and remmina-plugin-rdp from there (for us it worked everywhere, even in a VM). I'm going to copy the packages to sipe-collab and make pidgin-sipe depend on them so that patched remmina is installed by default.

  Found and fixed Sipe crash when huge amounts of data are being poured from Sipe to the RDP client.

### 2016-02-18
* Worked on replacing xfreerdp with remmina in order to get a nice scaling and scrolling desktop view
	- deployed in PPA
	- works in 15.04, but in 14.04 I've seen only black screen. Pinged Ove to re-test in his 14.04. We might need a fallback mechanism to xfreerdp for ancient distros.
* Discussed with Niklas about application sharing, XMPP and Jingle.
* I should have a look at https://github.com/bmiklautz/debian-freerdp2 which is going to be the next official freerdp in Debian anc check if it ain't broken.

### 2016-02-17
* Two new patches for libnice that should address the relay issue (already in [PPA](https://launchpad.net/~sipe-collab/+archive/ubuntu/ppa)):
	- https://phabricator.freedesktop.org/D785
	- https://phabricator.freedesktop.org/D786

  Four lines of code worth of day and a half debugging.

  Pinged Ove to also re-test his screen sharing issue as it might be because of this bug.

* Tested call, filetransfer, and appshare with aforementioned changes. Tried scenario with Pidgin accessing Lync behind an Edge Server from the internet.
	- Establishing connection through relay server seems reliable
	- Sharing my desktop is somewhat laggy, Pidgin uses over 100% CPU at times
	- Couldn't establish a call to the Lync Test Call Bot from then internet. Data flow is unobstructed because I can hear the bot and my record being played back, but libnice doesn't signal established connection and Sipe times out the call after 30 s. Works inside corporate network, same as pc2pc calls from the internet. Strange.
	- Experienced libnice segfault in nice_socket_is_reliable(). Similar issue is [reported](https://phabricator.freedesktop.org/T3452) and has a comment from Philip Withnall (libnice upstream) how to fix, but the ticket has been stale since November. Seems I shall step in and finish the work.

* Rebased our Sipe patches on top of current Sipe upstream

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

  