## table des matières

[architecture](#architecture)  
[préparer la carte SD depuis OS X](#sdcard)  
[se connecter au Rpi en SSH](#firstssh)  
[configurer le système](#setup)  
[gérer les packages](#packages)  
[installer le serveur VPN l2tp/ipsec](#vpn)  
[sécuriser avec un firewall](#firewall)  
[configurer le modem](#modem)  
[sources](#sources)  

## <a name="architecture"></a>architecture

<pre><code>internet -------------------------------- modem -------------------------------- Rpi
                            [IP publique]       [192.168.1.254]                  [192.168.1.253]</code></pre>

## <a name="sdcard"></a>préparer la carte SD depuis OS X

lister les disques
<pre><code>$ diskutil list</code></pre>

copier l'image sur la carte
<pre><code>$ sudo dd if=[chemin de l'image] of=[carte SD] bs=1m</code></pre>

par exemple : carte SD = `/dev/disk1`

la liste des images : http://www.raspberrypi.org/downloads

## <a name="firstssh"></a>se connecter au Rpi en SSH

<pre><code>$ ssh pi@[adresse dynamique du Rpi obtenue par DHCP]</code></pre>

par défaut, mot de passe du compte `pi` : `raspberry`

## <a name="setup"></a>configurer le système

### au premier démarrage

<pre><code>$ sudo raspi-config</code></pre>

* `memory split` pour modifier l'allocation de la mémoire : choisir 16
* si `configure_keyboard`, taper `setxkbmap fr` pour mettre le clavier en français

### modifier le mot de passe root

<pre><code>$ sudo passwd root</code></pre>

### installer l'éditeur de texte VIM

<pre><code>$ sudo apt-get install vim
$ sudo update-alternatives --config editor</code></pre>

### modifier la configuration de `sudo`

<pre><code>$ sudo visudo</code></pre>
et supprimer la ligne concernant l'utilisateur `pi`

### modifier la configuration réseau pour utiliser une IP fixe

<pre><code>$ sudo vim /etc/network/interfaces
---------
iface eth0 inet static
address 192.168.1.253
netmask 255.255.255.0
gateway 192.168.1.254</code></pre>

<pre><code>$ sudo vim /etc/resolv.conf
---------
nameserver 192.168.1.254</code></pre>

redémarrer les services
<pre><code>$ sudo /etc/init.d/networking restart</code></pre>

### configurer ssh

<pre><code>$ sudo /etc/ssh/sshd_config
---------
[...]
PermitRootLogin no
[...]
X11Forwarding no
[...]
AllowUsers pi
</code></pre>

redémarrer le service
<pre><code>$ sudo /etc/init.d/ssh restart</code></pre>

### configurer le serveur de temps

<pre><code>$ sudo apt-get install ntpdate
$ sudo ntpdate -u ntp.ubuntu.com</code></pre>

## <a name="packages"></a>gérer les packages

voir la liste des commandes `apt-get` exécutées
<pre><code>$ more /var/log/apt/history.log</code></pre>

cet historique permet d'identifier les packages à supprimer

supprimer des packages inutiles et de leurs dépendances
<pre><code>$ sudo apt-get purge --auto-remove scratch smartsim penguinspuzzle debian-reference-en dillo
$ sudo apt-get purge --auto-remove idle3 python3-tk idle python-pygame python-tk
$ sudo apt-get purge --auto-remove lightdm gnome-themes-standard gnome-icon-theme raspberrypi-artwork
$ sudo apt-get purge --auto-remove omxplayer wpagui
$ sudo apt-get purge --auto-remove gvfs-backends gvfs-fuse desktop-base lxpolkit netsurf-gtk zenity
$ sudo apt-get purge --auto-remove xdg-utils xpdf gtk2-engines alsa-utils lxde lxtask menu-xdg gksu midori
$ sudo apt-get purge --auto-remove xserver-xorg xinit xserver-xorg-video-fbdev
$ sudo apt-get purge --auto-remove dbus-x11 libx11-6 libx11-data libx11-xcb1 x11-common x11-utils
$ sudo apt-get purge --auto-remove lxde-icon-theme gconf-service gconf2-common</code></pre>

mettre à jour le système
<pre><code>$ sudo apt-get update
$ sudo apt-get upgrade</code></pre>

purger tous les packages qui ne sont plus utilisés
<pre><code>$ sudo apt-get autoremove</code></pre>

## <a name="vpn"></a> installer le serveur VPN l2tp/ipsec

installer les packages
<pre><code>$ sudo apt-get install openswan xl2tpd ppp lsof</code></pre>

éditer les fichiers de configuration
<pre><code>$ sudo vim /etc/ipsec.secrets
---------
192.168.1.254 %any : PSK "[clé secrète]"</code></pre>

<pre><code>$ sudo vim /etc/ipsec.conf
---------
version 2.0

config setup
        nat_traversal = yes
        virtual_private=%v4:192.168.1.0/16
        oe = off
        protostack = netkey

include /etc/ipsec.d/l2tp-psk.conf</code></pre>

<pre><code>$ sudo vim /etc/ipsec.d/l2tp-psk.conf
---------
conn L2TP-PSK-NAT
        rightsubnet = vhost:%priv
        also = L2TP-PSK-noNAT

conn L2TP-PSK-noNAT
        authby = secret
        pfs = no
        auto = add
        keyingtries = 3
        # we cannot rekey for %any, let client rekey
        rekey = no
        # l2tp-over-ipsec is transport mode
        type = transport
        # Apple iOS doesn't send delete notify so we need dead peer detection to detect vanishing clients
        dpddelay = 15
        dpdtimeout = 30
        dpdaction = clear
        # route and protocol
        left = 192.168.1.253
        leftprotoport = 17/1701
        leftnexthop = 192.168.1.254
        right = %any
        rightprotoport = 17/%any</code></pre>

<pre><code>$ sudo vim /etc/xl2tpd/xl2tpd.conf
---------
[global]
ipsec saref = yes

[lns default]
ip range = 192.168.1.231-192.168.1.235
local ip = 192.168.1.253
refuse chap = yes
refuse pap = yes
require authentication = yes
ppp debug = yes
pppoptfile = /etc/ppp/options
length bit = yes</code></pre>

<pre><code>$ sudo vim /etc/ppp/options
---------
require-mschap-v2
ms-dns 192.168.1.254
asyncmap 0
auth
crtscts
lock
hide-password
modem
debug
name l2tpd
proxyarp
lcp-echo-interval 30
lcp-echo-failure 4</code></pre>

<pre><code>$ sudo vim /etc/ppp/chap-secrets
---------
# Secrets for authentication using CHAP
# client        server  secret                  IP addresses
[login]         *       [password]              *</code></pre>

<pre><code>$ sudo vim /etc/sysctl.conf
---------
kernel.printk = 3 4 1 3
net.ipv4.ip_forward = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
vm.swappiness=1
vm.min_free_kbytes = 8192</code></pre>

<pre><code>$ sudo vim /etc/rc.local
---------
for vpn in /proc/sys/net/ipv4/conf/*; do
  echo 0 > $vpn/accept_redirects;
  echo 0 > $vpn/send_redirects;
done</code></pre>

<pre><code>$ sudo update-rc.d -f ipsec remove
$ sudo update-rc.d ipsec defaults</code></pre>

redémarrer les services
<pre><code>$ sudo /etc/init.d/xl2tpd restart
$ sudo /etc/init.d/ipsec restart</code></pre>

vérifier la configuration
<pre><code>$ sudo ipsec verify</code></pre>

## <a name="firewall"></a>sécuriser avec un firewall

<pre><code>$ sudo apt-get install shorewall</code></pre>

<pre><code>$ sudo vim /etc/default/shorewall
---------
[...]
startup=1
[...]</code></pre>

<pre><code>$ sudo vim /etc/shorewall/zones
---------
#ZONE          TYPE             OPTIONS             IN           OUT
#                                                   OPTIONS      OPTIONS
fw             firewall
net            ipv4
vpn            ipv4</code></pre>

<pre><code>$ sudo vim /etc/shorewall/interfaces
---------
#ZONE   INTERFACE       BROADCAST       OPTIONS
net     eth0            detect          dhcp,routefilter,tcpflags
vpn     ppp+            -</code></pre>

<pre><code>$ sudo vim /etc/shorewall/policy
---------
#SOURCE         DEST            POLICY          LOG LEVEL       LIMIT:BURST
fw              all             ACCEPT
net             all             DROP            info
vpn             fw              ACCEPT
vpn             net             ACCEPT

# The FOLLOWING POLICY MUST BE LAST
all             all             REJECT          info</code></pre>

<pre><code>$ sudo vim /etc/shorewall/rules
---------
#ACTION         SOURCE  DEST    PROTO   DEST    SOURCE
#                                       PORT(S) PORT(S)

# Drop Ping from the "bad" net zone.. and prevent your log from being flooded
Ping(ACCEPT)    net     fw

# Permit all ICMP traffic FROM fw TO net
ACCEPT          fw      net     icmp

# Permit SSH connection FROM net TO fw
ACCEPT          net     fw      tcp     22

# Permit l2tp/ipsec VPN FROM net TO fw
ACCEPT          net     fw      udp     500
ACCEPT          net     fw      udp     1701
ACCEPT          net     fw      udp     4500</code></pre>

vérifier la configuration
<pre><code>$ sudo shorewall check</code></pre>

redémarrer le service
<pre><code>$ sudo /etc/init.d/shorewall restart</code></pre>

## <a name="modem"></a>configurer le modem

ajouter des règles NAT des ports 1701, 500 et 4500 vers le Rpi (192.168.1.253)

## <a name="sources"></a>sources

* http://blog.bertelsen.co/2012/02/debian-squeeze-l2tpipsec-vpn-server.html
* http://ubuntuforums.org/showthread.php?t=1645473
* http://www.raspberrypi.org/phpBB3/viewtopic.php?f=36&t=31541
* http://wiki.debian.org/HowTo/shorewall
* http://www.shorewall.net/VPNBasics.html
* http://www.shorewall.net/IPSEC-2.6.html#RW-L2TP
* https://gist.github.com/kryptek/7683862
* http://www.linuxquestions.org/questions/linux-networking-3/problems-with-openswan-cannot-get-ipsec-l2tp-vpn-working-896600/