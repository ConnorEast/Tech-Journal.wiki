<!DOCTYPE html>
<html><head></head><body>

<h3>Installing OSQuery on Web01</h3>
<table>
<tr><th>System</th><th>Command</th><th>Purpose / image</th></tr>
<tr><td>[FW01](configure)</td><td>delete firewall name DMZ-to-WAN rule 999 disable</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>yum install yum-utils</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo yum-config-manager --enable osquery-s3-rpm-repo</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo yum install osquery</td><td></td></tr>
<tr><td>[FW01](configure)</td><td>set firewall name DMZ-to-WAN rule 999 disable</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery.conf</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo systemctl start osqueryd</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo systemctl status osqueryd</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td></td><td></td></tr>
<tr><td>[WEB01](cli)</td><td></td><td></td></tr>
<tr><td>[WEB01](cli)</td><td></td><td></td></tr>
<tr><td>[WEB01](cli)</td><td></td><td></td></tr>
<tr><td>[WEB01](cli)</td><td></td><td></td></tr>
</table>












<h3>Sources:</h3>
<ul>
<li>https://osquery.io/downloads/official/5.15.0</li>
<li>https://osquery.readthedocs.io/en/stable/installation/install-linux/</li>
</ul>






</body>