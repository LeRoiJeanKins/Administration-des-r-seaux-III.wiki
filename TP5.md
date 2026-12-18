<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab 5 ‐ SNMP</h1>
<p><strong>Group 9: Mustafa Hasanov, Arnaud Peeters</strong><br><strong>Status:</strong> <em>In Progress (Draft)</em></p>
<hr>
<h2>Overview</h2>
<p>In this lab we add monitoring to our infrastructure. We deploy <strong>LibreNMS</strong> in Docker on a new Debian 13 VM (<code>librenms-srv</code>) and use <strong>SNMP</strong> to watch the two hypervisors of our Proxmox cluster <strong><code>cluster09</code></strong> (<code>hyps0901</code> and <code>hyps0902</code>).</p>
<p>LibreNMS is the manager. Every 5 minutes it sends requests to the SNMP agent (<code>snmpd</code>) on each hypervisor (UDP 161) and saves the answers (CPU, RAM, disks, interfaces, uptime) to draw graphs. The hypervisors can also send a message to LibreNMS by themselves when something happens: this is a trap (UDP 162).</p>
<p>Our main goals for this session are to:</p>
<ul>
<li>Deploy a LibreNMS server with Docker Compose.</li>
<li>Install and configure the SNMP agent on <code>hyps0901</code> and <code>hyps0902</code>.</li>
<li>Add both hypervisors in LibreNMS and check that they are monitored.</li>
<li>Write a synthesis on SNMP (OID/MIB, community, SNMPv3, traps) with Wireshark captures.</li>
</ul>
<hr>
<h2>Infrastructure</h2>
<h3>Network Diagram</h3>
<pre><code class="language-text">                      VLAN 90 (10.9.0.0/24)                     Management network (172.31.80.0/24)
 +----------------------+      +--------------+      +-------------------------------------+
 | librenms-srv         |      |  pfSense     |      | hyps0901  172.31.80.9   (snmpd)     |
 | 10.9.0.20            |------|  fws0901     |------| hyps0902  172.31.80.109 (snmpd)     |
 | Docker: LibreNMS     |      | 10.9.0.254   |      +-------------------------------------+
 +----------------------+      | 172.31.80.202|
   requests UDP 161  --------&gt;  +--------------+  &lt;----------- traps UDP 162
</code></pre>
<h3>IP Addressing Plan</h3>

Component | IP Address | Network | Role
-- | -- | -- | --
librenms-srv | 10.9.0.20/24 (static) | VLAN 90 | LibreNMS server
hyps0901 | 172.31.80.9/24 | Management (vmbr0) | Proxmox node 1, SNMP agent
hyps0902 | 172.31.80.109/24 | Management (vmbr0) | Proxmox node 2, SNMP agent
fws0901 (pfSense) | 10.9.0.254 / 172.31.80.202 | VLAN 90 / MGM | Gateway of VLAN 90


<p>There are three levels: <code>noAuthNoPriv</code> (only a user name), <code>authNoPriv</code> (authentication, no encryption) and <code>authPriv</code> (both). We used <code>authPriv</code> on <code>hyps0902</code>. The downside is the configuration: two passwords per user, and the algorithms must be the same on both sides.</p>
<h3>5. SNMP Traps</h3>
<p>With polling, LibreNMS asks every 5 minutes, so a problem can stay unseen for up to 5 minutes. With a trap, the agent sends the message to the manager on UDP 162 right when the event happens: an interface goes down, the machine reboots (coldStart), a limit is reached. The trap contains an OID that says which event it is, and values with the details (for example which interface).</p>
<p>A trap gets no answer, so if the packet is lost nobody knows. An inform is the same message, but the manager has to answer, and the agent sends it again if no answer comes.</p>
<p>LibreNMS uses both: polling for the graphs, traps to know quickly.</p>
<h3>6. Wireshark Analysis</h3>
<p>We captured the traffic on <code>librenms-srv</code> and opened the file in Wireshark:</p>
<pre><code class="language-bash">apt install -y tcpdump
tcpdump -i ens18 -w /tmp/snmp.pcap 'udp port 161 or udp port 162'
# Ctrl+C after a poll, a snmpwalk and the test trap
# then copy /tmp/snmp.pcap to the jump server (scp or WinSCP)
</code></pre>
<p>Display filter: <code>snmp</code></p>
<h4>Capture 1: SNMPv2c Polling</h4>
<p><em>(Placeholder : <code>![Wireshark v2c List](screenshots/tp5_ws_v2c_list.png)</code>)</em></p>
<blockquote>
<p><strong>[TODO]</strong> Commenter : requêtes de <code>10.9.0.20</code> vers <code>172.31.80.9:161</code> et réponses. La requête et sa réponse ont le même <code>request-id</code>, c'est comme ça que LibreNMS les associe (UDP n'a pas de connexion).</p>
</blockquote>
<h4>Capture 2: v2c Packet Detail</h4>
<p><em>(Placeholder : <code>![Wireshark v2c Detail](screenshots/tp5_ws_v2c_detail.png)</code>)</em></p>
<blockquote>
<p><strong>[TODO]</strong> Commenter : <code>version: v2c (1)</code>, <code>community: Gr09-m0nit</code> en clair, PDU <code>get-response</code>, OID <code>1.3.6.1.2.1.1.5.0</code> avec la valeur <code>hyps0901</code>.</p>
</blockquote>
<h4>Capture 3: Trap</h4>
<p><em>(Placeholder : <code>![Wireshark Trap](screenshots/tp5_ws_trap.png)</code>)</em></p>
<blockquote>
<p><strong>[TODO]</strong> Commenter : envoyé par <code>172.31.80.9</code> vers le port 162 de LibreNMS sans requête avant, PDU <code>snmpV2-trap</code>, <code>snmpTrapOID.0 = 1.3.6.1.6.3.1.1.5.3</code> (linkDown).</p>
</blockquote>
<h4>Capture 4: SNMPv3</h4>
<p><em>(Placeholder : <code>![Wireshark v3](screenshots/tp5_ws_v3.png)</code>)</em></p>
<blockquote>
<p><strong>[TODO]</strong> Commenter : on voit <code>msgVersion: snmpv3</code>, le user <code>librenms</code> et l'engine ID, mais le contenu est <code>encryptedPDU</code>. Même requête que la capture 2, mais l'OID et la valeur ne sont plus lisibles.</p>
</blockquote>
<hr>
<h2>Issues Encountered &amp; Solutions</h2>
<h3>Issue 1 – librenms-srv cannot reach the hypervisors</h3>
<ul>
<li><strong>The Challenge:</strong> <code>librenms-srv</code> is in VLAN 90 and the nodes are in the management network. The request goes through pfSense, but the default gateway of the nodes is <code>172.31.80.254</code>, not pfSense. The answer can take another way and never come back, or pfSense can block the traffic.</li>
<li><strong>The Fix:</strong> <code>[TODO: indiquer la solution réellement utilisée]</code>
<ul>
<li>In pfSense, <strong>Firewall &gt; Rules &gt; VLAN90 (OPT2)</strong>: allow UDP from <code>10.9.0.20</code> to <code>172.31.80.0/24</code> port 161 (and ICMP to test). On the MGM interface, allow UDP 162 from <code>172.31.80.0/24</code> to <code>10.9.0.20</code>.</li>
<li>Then <strong>either</strong> a route on each node back to VLAN 90 through pfSense: add <code>post-up ip route add 10.9.0.0/24 via 172.31.80.202</code> under <code>vmbr0</code> in <code>/etc/network/interfaces</code>;</li>
<li><strong>or</strong> an outbound NAT rule in pfSense (<strong>Firewall &gt; NAT &gt; Outbound</strong>, mode Hybrid, interface MGM, source <code>10.9.0.0/24</code>). The nodes then see the requests coming from <code>172.31.80.202</code>, so <code>10.9.0.20</code> must be replaced by <code>172.31.80.202</code> in the <code>rocommunity</code> lines.</li>
</ul></li>
</ul>
<h3>Issue 2 – <code>[TODO: ex. HTTP 500 on the web interface]</code></h3>
<ul>
<li><strong>The Challenge:</strong> <code>[TODO]</code></li>
<li><strong>The Fix:</strong> <code>[TODO: ex. chown -R 1000:1000 /opt/librenms/librenms then docker compose restart]</code></li>
</ul>
<h3>Issue 3 – <code>[TODO: Titre du problème rencontré]</code></h3>
<ul>
<li><strong>The Challenge:</strong> <code>[TODO]</code></li>
<li><strong>The Fix:</strong> <code>[TODO]</code></li>
</ul>
<hr>
<h2>Lessons Learned</h2>
<ul>
<li><code>[TODO: Ajouter les points clés retenus après la réalisation du labo]</code></li>
</ul>
<hr>
<h2>Tips, Troubleshooting &amp; FAQ</h2>
<h3>Useful commands?</h3>
<pre><code class="language-bash"># on librenms-srv
cd /opt/librenms
docker compose ps                              # state of the containers
docker compose logs -f librenms                # logs of the web container
docker compose restart                         # restart everything
docker compose pull &amp;&amp; docker compose up -d    # update LibreNMS
docker compose exec librenms lnms user:add -r admin newadmin   # new admin if the password is lost

# on a node
systemctl status snmpd
journalctl -u snmpd -n 50
snmpwalk -v2c -c &lt;community&gt; 127.0.0.1 system
</code></pre>
<h3>What to do with "Timeout: No Response" when adding a device?</h3>
<ol>
<li>Ping the node from <code>librenms-srv</code> (routing and pfSense, see <strong>Issue 1</strong>).</li>
<li>On the node, <code>ss -ulnp | grep 161</code> must show <code>0.0.0.0:161</code>, not only <code>127.0.0.1</code>.</li>
<li>The address in <code>rocommunity</code> must be the one the node sees: <code>10.9.0.20</code>, or the pfSense address if NAT is used.</li>
<li>Check the Proxmox firewall rule for UDP 161.</li>
</ol>
<h3>Why is the device added but without graphs?</h3>
<p>Wait 5 minutes or run <code>lnms device:poll &lt;ip&gt;</code>. Check that <code>librenms_dispatcher</code> is <code>Up</code>.</p>
<hr>
<h2>AI Usage &amp; Bibliography</h2>
<h3>AI Usage</h3>
We used an AI assistant (Claude, Anthropic) to propose the plan of this page and a first version of the installation steps. We ran and checked every command on our own infrastructure. We wrote the theory part ourselves from the sources below.</p>
<h3>Bibliography</h3>
<ul>
<li>Case, J., Fedor, M., Schoffstall, M., &amp; Davin, J. (1990). <em>A Simple Network Management Protocol (SNMP)</em> (RFC 1157). IETF. https://www.rfc-editor.org/rfc/rfc1157</li>
<li>Presuhn, R. (Ed.). (2002). <em>Version 2 of the Protocol Operations for SNMP</em> (RFC 3416). IETF. https://www.rfc-editor.org/rfc/rfc3416</li>
<li>Harrington, D., Presuhn, R., &amp; Wijnen, B. (2002). <em>An Architecture for Describing SNMP Management Frameworks</em> (RFC 3411). IETF. https://www.rfc-editor.org/rfc/rfc3411</li>
<li>Blumenthal, U., &amp; Wijnen, B. (2002). <em>User-based Security Model (USM) for SNMPv3</em> (RFC 3414). IETF. https://www.rfc-editor.org/rfc/rfc3414</li>
<li>Wijnen, B., Presuhn, R., &amp; McCloghrie, K. (2002). <em>View-based Access Control Model (VACM) for SNMP</em> (RFC 3415). IETF. https://www.rfc-editor.org/rfc/rfc3415</li>
<li>Blumenthal, U., Maino, F., &amp; McCloghrie, K. (2004). <em>The AES Cipher Algorithm in the SNMP User-based Security Model</em> (RFC 3826). IETF. https://www.rfc-editor.org/rfc/rfc3826</li>
<li>McCloghrie, K., Perkins, D., &amp; Schoenwaelder, J. (1999). <em>Structure of Management Information Version 2 (SMIv2)</em> (RFC 2578). IETF. https://www.rfc-editor.org/rfc/rfc2578</li>
<li>LibreNMS. (n.d.). <em>LibreNMS Documentation</em>. Retrieved, from https://docs.librenms.org/</li>
<li>LibreNMS. (n.d.). <em>librenms/docker</em> [GitHub repository]. Retrieved, from https://github.com/librenms/docker</li>
<li>Docker Inc. (n.d.). <em>Install Docker Engine on Debian</em>. Retrieved, from https://docs.docker.com/engine/install/debian/</li>
<li>Net-SNMP. (n.d.). <em>snmpd.conf(5) manual page</em>. Retrieved, from http://www.net-snmp.org/docs/man/snmpd.conf.html</li>
<li>Wireshark Foundation. (n.d.). <em>SNMP</em>. Wireshark Wiki. Retrieved , from https://wiki.wireshark.org/SNMP</li>
</ul></body></html><!--EndFragment-->
</body>
</html>