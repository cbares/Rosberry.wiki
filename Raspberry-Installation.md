# Préparation du Raspberry

Téléchargez l'image "Raspberry Pi OS (64-bit)" et installez la sur la carte SD, disponible à cette adresse:

<https://www.raspberrypi.org/downloads/raspberry-pi-os/>

Pour l'installation sur la carte SD, vous pouvez utiliser BalenaEtcher: <https://www.balena.io/etcher/> ou le rpi-imager


# Configuration de l'image

Remontez la carte SD, vous devez avoir 2 partitions: `boot` et `rootfs`.

Ajoutez les fichiers suivants sur la partition boot afin de rendre votre Raspberry accessible par ssh sur le réseau wifi:

* `ssh`: créez un fichier qui porte ce nom sur la partition de boot (peut importe ce qu'il contient) pour lancer automatiquement le serveur SSH au démarrage.
* `wpa_supplicant.conf` pour activer le wifi: 

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=FR

network={
 ssid="<Name of your wireless LAN>"
 psk="<Password for your wireless LAN>"
}
```
Le mot de passe peut être crypté en utilisant le logiciel `wpa_passphrase` sous linux. Plusieurs sections `network` peuvent être ajouté, un par point d'accès.

Pour activer le port série sur connecteur GPIO, sur la partition boot, modifiez le fichier `config.txt` pour ajouter à la fin les lignes suivantes:

```
enable_uart=1
dtoverlay=disable-bt
```

Pour que le noyau libère le port UART, retirez l'option suivante dans le fichier `cmdline.txt`: 
```
console=serial0,115200
```

Sur la partition root, modifiez les fichiers `/etc/hostname` et `/etc/hosts` afin de modifier le nom de votre Raspberry. Par exemple, remplacez le par `rosberrypi4`.
