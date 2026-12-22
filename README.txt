GUIA RAPIDA - 2da INSTANCIA ANSIBLE (ROL MOODLE - openSUSE 16.0)
Repositorio: https://github.com/BrunoSC32/Ansible-scripts-ASO.git

====================================================================
ESCENARIOS SOPORTADOS
====================================================================
- Escenario 1 (2 PCs / Grupal): PC Master (Ansible + Git) y PC/VM
  Host limpia con openSUSE 16.0 en la misma red.
- Escenario 2 (1 sola PC / Individual): PC fisica (o VM Master) y
  VM Host limpia de openSUSE 16.0 en modo Bridged o Host-Only.

====================================================================
1. PREPARAR EL HOST DESTINO (VM limpia openSUSE 16.0)
====================================================================
(Antes de correr Ansible, tomar un Base Snapshot sin Apache/PHP/MySQL)

sudo zypper install -y openssh python3
sudo systemctl enable --now sshd
ip -4 addr

Anotar la IP de la interfaz de red y el usuario SSH con sudo.

====================================================================
2. PREPARAR EL MASTER Y CLONAR EL REPOSITORIO
====================================================================
sudo zypper install -y git ansible openssh   # En openSUSE
# (En Ubuntu/Debian: sudo apt update && sudo apt install -y git ansible openssh-client)

git clone https://github.com/BrunoSC32/Ansible-scripts-ASO.git
cd Ansible-scripts-ASO

====================================================================
3. CONFIGURAR INVENTARIO (SIN USUARIO NI CONTRASENA VISIBLES)
====================================================================
cp hosts.example hosts
nano hosts

Dejar la linea asi (reemplazar <IP_DESTINO>):
[servidores]
opensuse ansible_host=<IP_DESTINO> ansible_python_interpreter=/usr/bin/python3

Configurar llave SSH (recomendado, evita pasar clave en texto plano):
ssh-keygen -t ed25519
ssh-copy-id <USUARIO_DESTINO>@<IP_DESTINO>

Probar conectividad con Ansible:
ansible all -u <USUARIO_DESTINO> -m ping

(Si no usas llave SSH, agrega -k -K al comando ansible-playbook)

====================================================================
4. EJECUTAR UNICAMENTE EL ROL MOODLE
====================================================================
Validar sintaxis:
ansible-playbook moodle.yml --syntax-check

Desplegar Moodle midiendo tiempo:
time ansible-playbook moodle.yml -u <USUARIO_DESTINO> --ask-become-pass

Alternativa con tags desde site.yml:
time ansible-playbook site.yml --tags moodle -u <USUARIO_DESTINO> --ask-become-pass

Resultado esperado: failed=0

====================================================================
5. DESPLEGAR TODO EL PROYECTO (OPCIONAL: Tasks 3, 4 y 5 + Moodle)
====================================================================
ansible-galaxy collection install -r requirements.yml
time ansible-playbook site.yml -u <USUARIO_DESTINO> --ask-become-pass

====================================================================
6. VERIFICACION DE MOODLE
====================================================================
Navegador: http://<IP_DESTINO>/moodle
Usuario:   admin
Clave:     Admin123!

Base de datos MariaDB:
- Base:    moodle (utf8mb4)
- Usuario: moodleuser
- Clave:   moodle123

En el servidor destino (opcional):
sudo systemctl status apache2 mysql
crontab -u wwwrun -l
mysql -u moodleuser -pmoodle123 -e "SHOW DATABASES;"
