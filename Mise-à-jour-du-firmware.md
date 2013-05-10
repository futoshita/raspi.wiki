vérifier la version en cours d'utilisation  
`$ sudo /opt/vc/bin/vcgencmd version`

installer les packages nécessaires  
`$ sudo apt-get install ca-certificates git-core binutils`

récupérer le script `rpi-update`  
`$ sudo wget https://raw.github.com/Hexxeh/rpi-update/master/rpi-update`

déplacer le script et modifier les droits  
<pre><code>$ sudo cp rpi-update /usr/local/bin/rpi-update
$ sudo chmod +x /usr/local/bin/rpi-update</code></pre>

exécuter le script de mise à jour  
`$ sudo rpi-update`

en cas de souci : http://www.sharedtutor.com/2013/04/how-to-fix-unbootable-raspberry-pi.html

source : https://github.com/Hexxeh/rpi-update