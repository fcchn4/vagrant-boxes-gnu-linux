# Vagrant Base Box

Base Box de Vagrant para VirtualBox basada en sistemas operativos GNU/Linux.

Documentación en español.

## Características

- Debian GNU/Linux 13 (Trixie) - Primer Box
- Arquitectura: amd64
- Provider: VirtualBox
- Usuario **vagrant**
- OpenSSH Server
- VirtualBox Guest Additions
- Acceso mediante clave pública oficial de Vagrant
- Configuración optimizada para Vagrant

---

# Requisitos

Software utilizado para construir Vagrant Box Base.

| Software   | Versión     |
| ---------- | ----------- |
| VirtualBox | 7.2.14      |
| Vagrant    | 2.4.9       |
| Debian     | 13 (Trixie) |

---

# 1. Crear la máquina virtual

Crear una máquina virtual con las siguientes características.

| Parámetro      | Valor           |
| -------------- | --------------- |
| Tipo           | Linux           |
| Versión        | Debian (64-bit) |
| Memoria        | 2048 MB         |
| CPU            | 2               |
| Disco          | 8 GB            |
| Disco dinámico | Sí              |
| Controlador    | SATA            |
| Red            | NAT             |

Instalar Debian utilizando una instalación mínima.

---

# 2. Actualizar el sistema

```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

---

# 3. Instalar paquetes requeridos

```bash
sudo apt install -y \
    openssh-server \
    sudo \
    curl \
    wget \
    build-essential \
    dkms \
    linux-headers-$(uname -r) \
    vim

sudo apt purge -y vim-tiny
```

Verificar que SSH se encuentre funcionando.

```bash
systemctl status ssh
```

Debe aparecer:

```
Active: active (running)
```

---

# 4. Crear el usuario vagrant

```bash
sudo useradd -m -s /bin/bash vagrant

sudo passwd vagrant
```

Contraseña

```
vagrant
```

Agregar al grupo sudo

```bash
sudo usermod -aG sudo vagrant
```

---

# 5. Configurar sudo sin contraseña

Crear el archivo

```
/etc/sudoers.d/vagrant
```

Contenido

```text
vagrant ALL=(ALL) NOPASSWD:ALL
Defaults:vagrant !requiretty
```

Permisos

```bash
sudo chmod 440 /etc/sudoers.d/vagrant
```

---

# 6. Instalar la clave pública oficial de Vagrant

```bash
sudo mkdir -p /home/vagrant/.ssh
```

Descargar la clave oficial

```bash
curl -fsSL \
https://raw.githubusercontent.com/hashicorp/vagrant/main/keys/vagrant.pub \
| sudo tee /home/vagrant/.ssh/authorized_keys
```

Asignar permisos

```bash
sudo chmod 600 /home/vagrant/.ssh/authorized_keys
sudo chown -R vagrant:vagrant /home/vagrant/.ssh
```

---

# 7. Configurar SSH

Editar

```
/etc/ssh/sshd_config
```

Verificar que existan las siguientes opciones.

```
PubkeyAuthentication yes
PasswordAuthentication yes
UseDNS no
```

Reiniciar SSH

```bash
sudo systemctl restart ssh
```

---

# 8. Instalar VirtualBox Guest Additions

Descargar la ISO correspondiente a la versión instalada de VirtualBox.

```bash
wget http://download.virtualbox.org/virtualbox/7.2.14/VBoxGuestAdditions_7.2.14.iso
```

Montar la imagen

```bash
sudo mkdir /mnt/vbox
sudo mount -o loop VBoxGuestAdditions_7.2.14.iso /mnt/vbox
```

Instalar

```bash
sudo /mnt/vbox/VBoxLinuxAdditions.run
```

Desmontar

```bash
sudo umount /mnt/vbox
```

Reiniciar

```bash
sudo reboot
```

Verificar

```bash
lsmod | grep vbox
```

---

# 9. Limpiar el sistema

Eliminar paquetes innecesarios

```bash
sudo apt autoremove -y
```

Eliminar cache

```bash
sudo apt clean
sudo rm -rf /var/cache/apt/archives/*
```

Vaciar logs

```bash
sudo journalctl --vacuum-time=1s
```

Eliminar historial

```bash
history -c
```

---

# 10. Eliminar Machine ID

```bash
sudo truncate -s 0 /etc/machine-id
sudo rm -f /var/lib/dbus/machine-id
sudo ln -s /etc/machine-id /var/lib/dbus/machine-id
```

---

# 11. Escribir ceros sobre el espacio libre

Este paso reduce considerablemente el tamaño final de la Box.

```bash
sudo dd if=/dev/zero of=/EMPTY bs=1M status=progress || true
sync
sudo rm /EMPTY
sync
```

**Nota:** Es normal que el comando finalice con el mensaje:

```
No space left on device
```

No elimina información del sistema; únicamente crea un archivo temporal lleno de ceros para facilitar la compactación del disco.

---

# 12. Apagar la máquina

```bash
sudo shutdown -h now
```

---

# 13. Compactar el disco

Desde el sistema anfitrión.

```bash
VBoxManage modifymedium disk ~/.VirtualBoxVMs/debian-box/debian-box.vdi --compact
```

> Ajustar la ruta según la ubicación de la máquina virtual.

---

# 14. Crear la Box

```bash
vagrant package \
    --base debian-box \
    --output trixie64.box
```

---

# 15. Agregar la Box localmente

```bash
vagrant box add \
    --name xn-debian/trixie64 \
    trixie64.box
```

---

# 16. Probar la Box

```bash
mkdir test-box
cd test-box
vagrant init xn-debian/trixie64
vagrant up
```

Conectarse

```bash
vagrant ssh
```

---

# Versionado

Se utiliza versionado semántico.

Ejemplo

| Versión | Descripción            |
| ------- | ---------------------- |
| 13.6.0  | Primera versión        |
| 13.6.1  | Correcciones           |
| 13.7.0  | Nuevas características |

---

# Publicación

Las Boxes se publican mediante GitHub Releases.

Cada Release contiene:

- Archivo `.box`
- SHA512
- Notas de la versión

Posteriormente, HCP Vagrant Registry referencia el archivo utilizando **External URL**.

---

# Verificación

```bash
vagrant up
vagrant ssh
sudo -l
systemctl status ssh
lsmod | grep vbox
```

Todos los comandos anteriores deben ejecutarse correctamente.

---

# Referencias

- [Vagrant Boxes Base](https://developer.hashicorp.com/vagrant/docs/boxes/base)
- [VirtualBox Provider Boxes](https://developer.hashicorp.com/vagrant/docs/providers/virtualbox/boxes)

# Licencia

GNU GENERAL PUBLIC LICENSE
