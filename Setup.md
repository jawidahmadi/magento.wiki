Exception\InputException: percentage_rate is a required field. 
     - apt-get update
     - apt-get install apache2 php php7.0-common libapache2-mod-php mysql-server php-mysql php-dom php-simplexml php-curl php-intl php-xsl php-mbstring php-zip php-xml php7.0-gd php7.0-mcrypt php7.0-iconv mysql-client composer
     - apache2 -v
     -  sudo a2enmod rewrite
     -  cd /etc/apache2
	 -  vi apache2.conf
	      ** /var/www/html rewrite all
     - systemctl restart apache2
     - cd /var/www/html
     - git clone https://github.com/magento/magento2.git
     - cd magento2/
     - sudo apt-get install php7.0-soap
     - systemctl restart apache2.service
     -  composer install
     -  systemctl restart apache2.service
     -  cd /var/www/html/magento2/
     -  chmod -R 755 /var/www/html/magento2/
     -  chmod -R 777 /var/www/html/magento2/var/
   26  chmod -R 777 /var/www/html/magento2/pub/
   27  chmod -R 777 /var/www/html/magento2/app/etc
   28  chmod -R 777 /var/www/html/magento2/generated/
   29  crontab -e
   30  msyql -u root -p
   31  cd /home/ubuntu/
   32  mysql -u -p
   33  mysql -u root -p
   34  cd /var/www/html/magento2/
   35  dir
   36  cd app/
   37  cd code/
   38  cd Magento/
   39  dir
   40  cd Tax
   41  cd Setup/
   42  vi RecurringData.php
   43  cd
if (empty($taxRateData->getData('percentage_rate'))) continue;

chown -R :www-data .
php bin/magento setup:uninstall

