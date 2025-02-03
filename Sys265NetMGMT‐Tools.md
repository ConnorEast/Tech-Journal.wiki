<!DOCTYPE html>
<html>
<head></head>
<body>
<h2>System Admin & Network Services 2</h2>
<h3>~~ Tool: LibreNMS ~~ <b><i>Team Name: </i></b>Codell ~~</h3> 
<br>
<p>LibreNMS is an open source network monitoring/management system designed to track stats such as health and performance of network connected devices. This can include switches routers, servers and other networked hardware. It is a relatively well known tool which allows for features such as automatic device discovery, Customicable Alerts, Network Monitoring, and customizable dashboards. It uses CDP, FDP, LLDP, OSPF,BGP,SNMP, and ARP respectively. Its notifactions can be sent via email, irc, slack or through other platforms. If you would like to read more about its functionality click the link located <a href="https://docs.librenms.org/index"> here </a></p>
<table><tr><th>Command Used</th><th>Explanation of Command</th></tr>
<tr><td>sudo yum update -y</td><td>This command updates all dependencies on Linux based devices/VM's/Et;all</td></tr>
<tr><td>sudo yum install <i src="https://docs.fedoraproject.org/en-US/epel/">epel-release</i> -y</td><td>Installs the Extra Packages for Enterprise Linux [EPEL] Repository</td></tr>
<tr><td>sudo yum install dnf -y</td><td>Installs the Dandified YUM module used for more modern linux systems. <i>Not fully neccessary</i></td></tr>
<tr><td>dnf –version</td><td>Checks the version number of DNF for cross comparison</td></tr>
<tr><td>sudo dnf update -y</td><td>Incase an older model was downloaded, this will check and install newer dependencies</td></tr>
<tr><td>dnf list installed</td><td>Lists all of the installed packages on your local machine</td></tr>
<tr><td>alias yum=dnf</td><td>creates an alias for the word yum to overide yum to use the dnf command</td></tr>
<tr><td>source ~/.bashrc</td><td>This command reloads the bash shell environment allowing for your device to properly reload the new dependencies</td></tr>
<tr><td>dnf -y install dnf-utils http://rpms.remirepo.net/enterprise/remi-release-8.rpm</td><td>downloads the dnf-utils package and the remi-release repository</td></tr>
<tr><td>dnf module reset php</td><td>removes any preconfigured settings for PHP. Used to remove Nagios Core settings</td></tr>
<tr><td>yum module enable php:remi-8.2</td><td>Sets the php download to look for version 8.2 when its installed</td></tr>
<tr><td>yum install -y php php-cli php-common php-opcache php-mcrypt php-gd php-curl php-mysql php-zip php-xml</td><td>Installs PHP and all of the other dependencies necessary</td></tr>
<tr><td>systemctl restart httpd</td><td>Restarts the MariaDB server if applicable</td></tr>
<tr><td>dnf install bash-completion cronie fping git ImageMagick mariadb-server mtr net-snmp net-snmp-utils nginx nmap php-fpm php-cli php-common php-curl php-gd php-gmp php-json php-mbstring php-process php-snmp php-xml php-zip php-mysqlnd python3 python3-PyMySQL python3-redis python3-memcached python3-pip python3-systemd rrdtool unzip</td><td>
<p> Downloads the following:</p>
<ul>
<li><i>Bash-Completion</i>: Allows bash command autocompletion</li>
<li><i>Cronie</i>: Allows the scheduling of jobs to run periodically</li>
<li><i>Fping</i>: Faster efficient ping</li>
<li><i>git</i>: a tool for the distribution and management of source code.</li>
<li><i>ImageMagick</i>: Creates, edits, and converts Bitmap Images</li>
<li><i>mariadb-server</i>: DB-Server used for data organization</li>
<li><i>mtr</i>: a network diagnostic tool combing ping and traceroute</li>
<li><i>net-snmp</i>: SNMP manager</li>
<li><i>net-snmp-utils</i>: Tools used by net-snmp to manage SNMP packates</li>
<li><i>nginx</i>: High performance web server</li>
<li><i>nmap</i>: Network exploration and security auditing tool</li>
<li><b>Et;all</b></li>
</ul>
</td></tr>
<tr><td>sudo systemctl stop sssd</td><td>Stops the SSSD service</td></tr>
<tr><td>rm -rf /var/lib/sss/db/*</td><td>Removes all data logged at "/var/lib/sss/db/" </td></tr>
<tr><td>sudo systemctl enable sssd</td><td>Enables the SSSD Service</td></tr>
<tr><td>sudo systemctl restart sssd</td><td>Restarts the SSSD SErvice</td></tr>
<tr><td>useradd librenms -d /opt/librenms -M -r -s "$(which bash)"</td><td> Creates a new user named librenms with a specified home directory of /opt/librenms and set their shell to default as a bash script shell.</td></tr>
<tr><td>cd /opt</td><td>Go to the opt directory</td></tr>
<tr><td>git clone https://github.com/librenms/libernms.git</td><td>Clone the librenms.git file from github.com and save it to /opt</td></tr>
<tr><td>chown -R libernms:libernms /opt/librenms</td><td>Give the newly downloaded file full access from user/directory libernms</td></tr>
<tr><td>chmod 771 /opt/librenms</td><td>Give Librenms user & members Read Write Execute functionality</td></tr>
<tr><td>setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/</td><td>sets the default ACL group read write and execute permisions for all 3 directories specified</td></tr>
<tr><td>setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/</td><td>Same as above but recursively</td></tr>
<tr><td>Sudo yum install gcc python3-devel</td><td>Installs and downloads the python3-devel module</td></tr>
<tr><td>
<ul><li>su - librenms</li>
<li>./scripts/composer_wrapper.php install --no-dev</li>
<li>exit</li></ul>
</td><td>Logs into the librenms user and run the composer_wrapper.php install script</td></tr>
<tr><td>wget https://getcomposer.org/composer-stable.phar
mv composer-stable.phar /usr/bin/composer
chmod +x /usr/bin/composer
</td><td></td></tr>
<tr><td>timedatectl set-timezone America/New_York</td><td></td></tr>
<tr><td>vi /etc/my.cnf.d/mariadb-server.cnf</td><td> 
<p>Append the following information</p>
<ul><li>innodb_file_per_table=1</li>
<li>lower_case_table_names=0</li></ul>
</td></tr>
<tr><td>systemctl enable mariadb</td><td> Enables the Database Server</td></tr>
<tr><td>systemctl restart mariadb</td><td> Restarts the Database Server</td></tr>
<tr><td>mysql -u root</td><td></td></tr>
<tr><td><i>CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
exit</i>
</td><td>Create a database user and give them Privilege's to call and add data to the database. Change password to match your desired password</td></tr>
<tr><td>cp /etc/php-fpm.d/www.conf /etc/php-fpm.d/librenms.conf</td><td></td></tr>
<tr><td>vi /etc/php-fpm.d/librenms.conf</td><td>
<p>Change the following information:</p>
<ul><li>Change “www” to [librenms]</li>
<li>Change "user" to [librenms]</li>
<li>Change "group" = [librenms]</li>
<li>listen = /run/php-fpm-librenms.sock</li></ul>
</td></tr>
<tr><td>vi /etc/nginx/conf.d/librenms.conf</td><td>
<p>Confirm the following information in librenms.conf</p>
<ul>
<li>
server {
 listen      80;
 server_name Librenms.east.local;
 root        /opt/librenms/html;
 index       index.php;

 charset utf-8;
 gzip on;
 gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;
 location / {
  try_files $uri $uri/ /index.php?$query_string;
 }
 location ~ [^/]\.php(/|$) {
  fastcgi_pass unix:/run/php-fpm-librenms.sock;
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  include fastcgi.conf;
 }
 location ~ /\.(?!well-known).* {
  deny all;
 }
}
</li>
</ul>
</td></tr>
<tr><td>systemctl enable --now nginx</td><td> Enables NGINX as your web interface</td></tr>
<tr><td>systemctl enable --now php-fpm</td><td>Enables php-form</td></tr>
<tr><td>Sudo cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/</td><td>Copies the timer service and schedule for librenms in order to the have them manageable via systemd</td></tr>
<tr><td>Sudo systemctl enable librenms-scheduler.timer</td><td>Enables the timer</td></tr>
<tr><td>Open your NMOM01 server ip address in a web browser in order to complete the rest of your setup.</td><td></td></tr>
</table>
<div>
<h3>Deliverable 4: Alert Setup</h3>
<p> step 1: Confirm rules are set </p>
<img src="https://github.com/user-attachments/assets/1dac0d54-9843-4e20-a8b3-978d29e442a5">
<p> step 2: Go to global settings > Alerting > change the email address and name to a specified email </p>
<img src="https://github.com/user-attachments/assets/e1a3afe1-e555-42f2-bb98-b0a0e703f401">
<img src="https://github.com/user-attachments/assets/e97baddf-22e7-40bd-ad38-3252771e3363">
<p> Step 3: Create an app password and put the authenticate code in the "SMPT Auth password"</p>
<img src="https://github.com/user-attachments/assets/df7f68b2-63b2-43bc-9baf-cfbb6a5e4d1c">
<img src= "https://github.com/user-attachments/assets/7670d566-da0a-49d5-9fee-3ec15b0a1d60">

Current Error:
<img src="https://github.com/user-attachments/assets/a9515eac-0d39-413a-b50d-2bed844846d6">

<h3>Pros And Cons</h3>

</div>

<div><h2>Sources Used:</h2>
<u>
<li>“How to Set up Timezone and NTP Synchronization on Ubuntu 14.04 [Quickstart].” DigitalOcean, www.digitalocean.com/community/tutorials/how-to-set-up-timezone-and-ntp-synchronization-on-ubuntu-14-04-quickstart. Accessed 1 Feb. 2025. </li>
<br>
<li>“Install DNF in Rhel/Centos 7 ⋆ ALexHost Srl.” ALexHost SRL, 6 Dec. 2024, alexhost.com/faq/install-dnf-in-rhel-centos-7/#:~:text=While%20RHEL%2FCentOS%207%20does,power%20and%20flexibility%20of%20DNF! </li>
<br>
<li>LibreNMS. “Home.” Home - LibreNMS Docs, docs.librenms.org/index. Accessed 1 Feb. 2025. </li>
<br>
<li>LibreNMS. “Install Librenms.” Installing LibreNMS - LibreNMS Docs, docs.librenms.org/Installation/Install-LibreNMS/#configure-php-fpm. Accessed 1 Feb. 2025. </li>
</ul>
</div>
<h1>Email Sent From TERMINAL</h1>
<img src="https://github.com/user-attachments/assets/b60c80df-5da3-47ce-9bd3-848573dc92dd">
<img src ="https://github.com/user-attachments/assets/654c7ee7-d8c1-4087-815f-90b112d9e227>"





<br><br><br>
<hr>
<h3>~~ Depricated Documentation: NAGIOS Core ~~</h3>
<h4>Nagios Core Overview:</h4>
<p>Nagios Core is an open-source Linux-based network monitoring tool which monitors and checks the availability, performance, and applications used by the hosts connected to it. The main purpose being to alert the system administrator should an issue occur on a network host. In regards to OS compatibility, Nagios Core can run on both Linux systems as well as Unix-like Systems. When compared to other similar network monitoring tools Nagios meets the following criterium:<p>
<ul>
<li>IP SLA Reports [IP Service Level Agreement]: Nagios measures network service performance, Latency, Jitter, Packet Loss, et;alls when the proper plug in is installed. ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>Logical Grouping: Logical Groupings, which allow for the segregation of hosts into user-defined groups, is natively available ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>Trending: Trending, Which tells you what network data is most actively used over the network , is natively available ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>Trend Prediction: Trend Prediction, Algorithmic  prediction of future network statistics, is not available using Nagios Core ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>Auto Discovery: Auto Discovery, Automatically locates network devices and hosts on the network, is available Via Plugins ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>SNMP compatibility: Nagios is able to Natively retrieve and report on SNMP statistics ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>Syslog Compatibility: Nagios is able to receive and report on Syslog files with the appropriate Plugins. ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>Triggers: Triggers alerting the administrator of various threshold violations in network data is Natively Available. ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>MIB compiler: MIB data can be Natively managed by NAGIOS core ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>Web app:  There is not a web based application available on Nagios core ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>Distributed Monitoring: Distributed Monitoring is natively available and it Can be used on more than one server in order to increase monitoring capabilities ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>Inventory: Nagios core natively keeps records on hardware/software inventories for the devices being monitored ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>Platform: The Platform was written in C ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>DATA storage method: Data is stored in either a  FlatFile or SQL format ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>License: Nagios was released under the GNUGPL License ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
<li>IPv6 Compatibility: Nagios Core Natively supports IPv6 monitoring of hosts ([Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems)).</li>
</ul>
<h4><b>Terminal Commands</b></h4>
<table><tr><th>System</th<th>Command</th><th>Reasoning</th></tr>
<tr><td>Nmon > term</td><td>setenforce 0</td><td></td></tr>
<tr><td>Nmon > term</td><td>Cd /etc/selinux/config</td><td>Change “enforcing” to “disabled” to turn off SELinux</td></tr>
<tr><td>Nmon > term</td><td>yum install httpd php php-cli gcc glibc glibc-common gd gd-devel net-snmp openssl-devel wget unzip -y</td><td>This command installs the dependencies needed</td></tr>
<tr><td>Nmon > term</td><td>useradd nagios</td><td></td></tr>
<tr><td>Nmon > term</td><td>groupadd nagcmd</td><td></td></tr>
<tr><td>Nmon > term</td><td>usermod -a -G nagcmd nagios</td><td></td></tr>
<tr><td>Nmon > term</td><td>usermod -a -G nagcmd apache</td><td></td></tr>
<tr><td>Nmon01 > TMP</td><td>Wget https://assets.nagios.com/downloads/nagioscore/releases/nagios-4.1.1.tar.gz</td><td></td></tr>
<tr><td>Nmon01 > TMP</td><td>Wget https://www.nagios-plugins.org/download/nagios-plugins-2.1.1.tar.gz</td><td></td></tr>
<tr><td>Nmon01 > TMP</td><td>tar zxf nagios-plugins-2.1.1.tar.gz</td><td></td></tr>
<tr><td>Nmon01 > TMP</td><td>Cd nagios-4.1.1</td><td></td></tr>
<tr><td>Nmon01 > nagios-4.1.1</td><td>./configure –with-command-group=nagcmd</td><td></td></tr>
<tr><td>Nmon01 > nagios-4.1.1</td><td>Sudo yum install make -y</td><td></td></tr>
<tr><td>Nmon01 > nagios-4.1.1</td><td>Make all</td><td></td></tr>
<tr><td>Nmon01 > nagios-4.1.1</td><td>Make install</td><td></td></tr>
<tr><td>Nmon01 > nagios-4.1.1</td><td>Make install-init</td><td></td></tr>
<tr><td>Nmon01 > nagios-4.1.1</td><td>Make install-commandmode</td><td></td></tr>
<tr><td>Nmon01 > nagios-4.1.1</td><td>Make install-webconf</td><td></td></tr>
<tr><td>Nmon01 > nagios-4.1.1</td><td>htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin</td><td></td></tr>
<tr><td>Nmon01 > nagios-4.1.1</td><td></td>cd /tmp/nagios-plugins-2.1.1<td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>./configure –with-nagios-user=nagios –with-nagios-group=nagios –with-openssl</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>make all</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>make install</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>chkconfig –add-nagios</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>chkconfig –level 35 nagios on</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>firewall-cmd –zone=public –add-port=80/tcp –permanent</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>firewall-cmd –reload</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>vi /etc/httpd/conf/httpds.conf</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>service http enable</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>Service http start</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>Service nagios enable</td><td></td></tr>
<tr><td>Nmon01 > nagios-plug…</td><td>Service nagios start</td><td></td></tr>
<tr><td>WKS01</td><td>Navigate to  web browser “10.0.5.11/nagios”</td><td></td></tr>

</body></html>











