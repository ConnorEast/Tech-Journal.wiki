### What is Media Wiki?  
  
Media wiki is a web-based page daemon that is used to host content. This can be active content such as videos and instructions, or passive content such as this page. In order for media wiki to work it must be allocated 48MB of ram and have a web server software **(apache/Nginx)**, PHP, and a database server **(MariaDB/MySQL)** installed. In order to download all of this to a linux based server you would use the following command:  
> _**"sudo apt-get (yum) install -y apache2 mariadb-server php php-intl php-mbstring php-xml php-apcu php-curl php-mysql"**_  
  
Next, we need to download media Wiki using one of the the following commands:  
> _**"wget https://releases.wikimedia.org/mediawiki/[insertversionhere]/mediawiki-[insertversionhere].tar.gz"**_  
> _**"curl -O https://releases.wikimedia.org/mediawiki/[insertversionhere]/mediawiki-[insertversionhere].tar.gz"**_  
  
Next, we will need to unzip the ".tar.gz" file. We can do that with the following command:  
> _**"tar -xzvf mediawiki-*.tar.gz"**_