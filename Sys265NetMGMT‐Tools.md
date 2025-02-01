<!DOCTYPE html>
<html>
<head></head>
<body>
<h2>System Admin & Network Services 2</h2>
<h3>~~ Tool: LibreNMD ~~ <b><i>Team Name: </i></b>Codell ~~</h3> 
<br>
<table><tr><th>Command Used</th><th>Explanation of Command</th></tr>
<tr><td>sudo yum update -y</td><td></td></tr>
<tr><td>sudo yum install epel-release -y</td><td></td></tr>
<tr><td>sudo yum install dnf -y</td><td></td></tr>
<tr><td>dnf –version</td><td></td></tr>
<tr><td>sudo dnf update -y</td><td></td></tr>
<tr><td>sudo dnf install package-name -y</td><td></td></tr>
<tr><td>sudo dnf remove package-name -y</td><td></td></tr>
<tr><td>dnf search package-name</td><td></td></tr>
<tr><td>dnf list installed</td><td></td></tr>
<tr><td>alias yum=dnf</td><td></td></tr>
<tr><td>source ~/.bashrc</td><td></td></tr>
<tr><td>dnf -y install dnf-utils http://rpms.remirepo.net/enterprise/remi-release-8.rpm</td><td></td></tr>
<tr><td>dnf module reset php</td><td></td></tr>
<tr><td>yum module enable php:remi-8.2</td><td></td></tr>
<tr><td>yum install -y php php-cli php-common php-opcache php-mcrypt php-gd php-curl php-mysql php-zip php-xml</td><td></td></tr>
<tr><td>systemctl restart httpd</td><td></td></tr>
<tr><td>dnf install bash-completion cronie fping git ImageMagick mariadb-server mtr net-snmp net-snmp-utils nginx nmap php-fpm php-cli php-common php-curl php-gd php-gmp php-json php-mbstring php-process php-snmp php-xml php-zip php-mysqlnd python3 python3-PyMySQL python3-redis python3-memcached python3-pip python3-systemd rrdtool unzip</td><td></td></tr>
<tr><td>sudo systemctl stop sssd</td><td></td></tr>
<tr><td>rm -rf /var/lib/sss/db/*</td><td></td></tr>
<tr><td>sudo systemctl enable sssd</td><td></td></tr>
<tr><td>sudo systemctl restart sssd</td><td></td></tr>
<tr><td>useradd librenms -d /opt/librenms -M -r -s "$(which bash)"</td><td></td></tr>
<tr><td>cd /opt</td><td></td></tr>
<tr><td>git clone https://github.com/librenms/libernms.git</td><td></td></tr>
<tr><td>chown -R libernms:libernms /opt/librenms</td><td></td></tr>
<tr><td>chmod 771 /opt/librenms</td><td></td></tr>
<tr><td>setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/</td><td></td></tr>
<tr><td>setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/</td><td></td></tr>
<tr><td>Sudo yum install gcc python3-devel</td><td></td></tr>
<tr><td>
<ul><li>su - librenms</li>
<li>./scripts/composer_wrapper.php install --no-dev</li>
<li>exit</li></ul>
</td><td></td></tr>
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
<tr><td>systemctl enable mariadb</td><td></td></tr>
<tr><td>systemctl restart mariadb</td><td></td></tr>
<tr><td>mysql -u root</td><td></td></tr>
<tr><td><i>CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
exit</i>
</td><td></td></tr>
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
<tr><td>systemctl enable --now nginx</td><td></td></tr>
<tr><td>systemctl enable --now php-fpm</td><td></td></tr>
<tr><td>Sudo cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/</td><td></td></tr>
<tr><td>Sudo systemctl enable librenms-scheduler.timer</td><td></td></tr>
<tr><td>Open your NMOM01 server ip address in a web browser in order to complete the rest of your setup.</td><td></td></tr>

</table>

<br><br><br>
<hr>
<h3>~~ Depricated Documentation: NAGIOS Core ~~</h3>



</body></html>











