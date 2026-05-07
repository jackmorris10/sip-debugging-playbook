<h1>SIP Debugging in Production: A Field Guide</h1>

<p>If you've ever stared at a SIP trace at 2 AM trying to figure out why half your calls are dropping after 32 seconds, this playbook is for you. It's a working reference for the failure modes that actually happen in production VoIP, not the textbook theory.</p>

<p>The examples here come from real deployments running Kamailio, FreeSWITCH, and Asterisk at scale. Most of the debugging commands work across distros. Adjust paths as needed.</p>

<h2>Tools You Should Have Installed</h2>

<p>Before chasing any production issue, make sure these are on your servers:</p>

<pre><code class="language-bash"># Packet capture and SIP-aware analysis
apt install -y tcpdump sngrep ngrep wireshark-common

# RTP analysis
apt install -y rtpengine-utils

# Kamailio runtime introspection
apt install -y kamailio-tools
</code></pre>

<p><code>sngrep</code> is the most underrated tool in the SIP world. It gives you a real-time call-flow ladder diagram from live traffic. If you're still using only <code>tcpdump</code> and <code>tshark</code>, you're working too hard.</p>

<h2>Issue 1: One-Way Audio</h2>

<p>This is the most common production complaint. The call connects, signaling looks clean, but one side hears nothing.</p>

<p>The root cause is almost always RTP not flowing in one direction. Run this on the SBC or media server:</p>

<pre><code class="language-bash">sngrep -r call-id-here
tcpdump -i eth0 -n udp portrange 10000-20000 -w rtp.pcap
</code></pre>

<p>Open the pcap in Wireshark, go to Telephony &rarr; RTP &rarr; RTP Streams. If you see one stream and not the reverse, you've found your problem.</p>

<p>Common culprits, in rough order of frequency:</p>

<ol>
  <li>NAT traversal failure (caller behind asymmetric NAT, no STUN/TURN configured)</li>
  <li>SDP advertising private IPs that don't route back</li>
  <li>RTPProxy or RTPEngine not bridging media correctly</li>
  <li>Firewall dropping return RTP because the conntrack entry expired</li>
</ol>

<p>If you're running Kamailio with RTPEngine, check the offer/answer flow:</p>

<pre><code class="language-bash">kamcmd rtpengine.show all
</code></pre>

<h2>Issue 2: Registration Failures Under Load</h2>

<p>Registrations work fine at low volume, then start failing past a few thousand concurrent endpoints. Classic.</p>

<p>Check the usrloc table size:</p>

<pre><code class="language-bash">kamcmd ul.dump | grep -c '^Contact'
</code></pre>

<p>If your registrar is hitting MySQL or PostgreSQL synchronously on every REGISTER, you'll bottleneck. The fix is usually one of:</p>

<ul>
  <li>Switch to <code>db_mode=1</code> (write-through with async flush)</li>
  <li>Move to in-memory only with periodic DB sync</li>
  <li>Use Redis-backed usrloc for high-scale deployments</li>
</ul>

<p>Teams running 50K+ registered endpoints typically end up with a custom Kamailio config tuned to their traffic patterns. This is usually where in-house teams without deep Kamailio internals experience hit a wall and either rebuild badly or bring in dedicated <a href=https://www.hirevoipdeveloper.com/staff-augmentation/hire-kamailio-developers/>Kamailio developers.</a></p>

<h2>Issue 3: WebRTC Calls Failing on First Connect</h2>

<p>WebRTC failures are almost always one of three things: ICE, DTLS, or transcoding.</p>

<p>ICE failures show up in the browser console as <code>ICE connection state: failed</code>. The usual cause is no working TURN server, or a TURN server unreachable from the client's network. Verify with:</p>

<pre><code class="language-bash">turnutils_uclient -v -t -u user -w pass turn.example.com
</code></pre>

<p>DTLS failures look healthy in SIP but the call drops at media setup. Check FreeSWITCH or Janus logs for fingerprint mismatches. This usually means SDP rewriting in your SBC is breaking the DTLS handshake.</p>

<p>Transcoding is the hidden killer. WebRTC negotiates Opus by default, but your downstream SIP trunk often wants G.711. If your media server is transcoding 500 concurrent calls on a single thread, you'll see CPU pin to 100% and call quality collapse:</p>

<pre><code class="language-bash">fs_cli -x "show codec"
fs_cli -x "show channels count"
</code></pre>

<h2>Issue 4: Calls Dropping at Exactly 32 Seconds</h2>

<p>Almost always a SIP timer issue: missing ACK after 200 OK, or RTP not flowing causing media timeout.</p>

<p>The 32-second drop is the SIP retransmission cycle (Timer F = 32 * T1). If the originating UA never receives an ACK to its 200 OK because of NAT or firewall issues on the return path, the call gets torn down.</p>

<p>Capture and grep for ACK presence:</p>

<pre><code class="language-bash">sngrep -I capture.pcap -c "Call-ID == 'call-id-here'"
</code></pre>

<p>If you see INVITE, 200 OK, and a series of retransmitted 200 OKs but no ACK, that's your smoking gun.</p>

<h2>Issue 5: Asterisk Dialplan Performance Degradation</h2>

<p>Asterisk dialplans built up over years tend to accumulate <code>Set</code> and <code>GotoIf</code> chains that scale poorly. Symptoms include high CPU on call setup and slow dialplan execution under load.</p>

<p>Profile with:</p>

<pre><code class="language-bash">asterisk -rx "core show channels verbose"
asterisk -rx "core show profile"
</code></pre>

<p>Move heavy logic out of the dialplan and into AGI or ARI handlers in Python or Go. Asterisk dialplan was never meant to be a programming language, even though the wiki examples make it look that way.</p>

<h2>Reading SIP Traces Fast</h2>

<p>The fastest way to read a SIP trace is to filter by Call-ID and look at three things:</p>

<ol>
  <li>The first 4xx, 5xx, or 6xx response (where it broke)</li>
  <li>The presence or absence of ACK after a 200 OK</li>
  <li>The SDP offer and answer (do they agree on codec, IP, and port?)</li>
</ol>

<p>Everything else is detail.</p>

<h2>Contributing</h2>

<p>Pull requests welcome. If you've hit a SIP failure mode that isn't documented here, open a PR with the symptom, the root cause, and the diagnostic command that surfaces it.</p>

<h2>Maintained By</h2>

<p>This playbook is maintained by the team at <a href="https://www.hirevoipdeveloper.com/">Hire VoIP Developer</a>, a B2B VoIP engineering and staff augmentation firm working with Asterisk, FreeSWITCH, Kamailio, OpenSIPS, and WebRTC. We help product teams and telecom operators ship production-grade VoIP infrastructure.</p>
