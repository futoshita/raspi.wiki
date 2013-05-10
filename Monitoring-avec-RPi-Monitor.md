Monitoring avec RPi-Monitor.

### installer les packages nécessaires

<pre><code>$ sudo apt-get install librrds-perl libhttp-daemon-perl libhttp-daemon-ssl-perl</code></pre>

### récupérer le package de l'application

<pre><code>$ wget https://github.com/XavierBerger/RPi-Monitor-deb/blob/master/packages/rpimonitor_1.0-1_all.deb?raw=true -O rpimonitor_1.0-1_all.deb</codee></pre>

### installer l'application

<pre><code>$ sudo dpkg -i rpimonitor_1.0-1_all.deb</code></pre>

### configurer `shorewall`

<pre><code>$ sudo vim /etc/shorewall/rules
---------
[…]
# Permit rpimonitor web GUI FROM net TO fw
ACCEPT          net     fw      tcp     8888
</code></pre>

### utiliser le navigateur pour accéder à l'application

http://[adresse ip du Rpi]:8888

### sources

* http://rpi-experiences.blogspot.fr/2013/05/rpi-monitor-raspberry-pi-self-monitoting.html#more
* http://www.raspberrypi.org/phpBB3/viewtopic.php?t=43235&p=346524
* https://github.com/XavierBerger/RPi-Monitor
