### vérifier la version en cours d'utilisation

<pre><code>$ sudo /opt/vc/bin/vcgencmd version</code></pre>

### installer les packages nécessaires

<pre><code>$ sudo apt-get install ca-certificates git-core binutils</code></pre>

### récupérer le script `rpi-update`

<pre><code>$ sudo wget https://raw.github.com/Hexxeh/rpi-update/master/rpi-update</code></pre>

### déplacer le script et modifier les droits

<pre><code>$ sudo cp rpi-update /usr/local/bin/rpi-update
$ sudo chmod +x /usr/local/bin/rpi-update</code></pre>

### exécuter le script de mise à jour

<pre><code>$ sudo rpi-update</code></pre>

### sources

* https://github.com/Hexxeh/rpi-update
* http://www.sharedtutor.com/2013/04/how-to-fix-unbootable-raspberry-pi.html
