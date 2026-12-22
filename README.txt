GUIA RAPIDA - 2da INSTANCIA ANSIBLE (ROL MOODLE - openSUSE 16.0)
Repositorio: https://github.com/RihitoDev/Ansible-Project.git

====================================================================
ESCENARIOS SOPORTADOS
====================================================================
- Escenario 1 (2 PCs): PC Master (Ansible + Git) y PC/VM Host limpia
  con openSUSE 16.0 en la misma red.
- Escenario 2 (1 PC / 2 VMs): VM Master (Ansible + Git) y VM Host
  limpia con openSUSE 16.0 en red NAT o Bridged.

====================================================================
1. PREPARAR EL HOST DESTINO (VM limpia openSUSE 16.0)
====================================================================
(Antes de correr Ansible, tomar un Base Snapshot sin Apache/PHP/MySQL)

sudo zypper install -y openssh python3
sudo systemctl enable --now sshd
sudo firewall-cmd --permanent --add-service=ssh && sudo firewall-cmd --reload
ip -4 addr

Anotar la IP de la interfaz de red y el usuario SSH con sudo.

====================================================================
2. PREPARAR EL MASTER Y CLONAR EL REPOSITORIO
====================================================================
sudo zypper install -y git ansible openssh

git clone https://github.com/RihitoDev/Ansible-Project.git
cd Ansible-Project

====================================================================
3. CONFIGURAR INVENTARIO (SIN USUARIO NI CONTRASENA VISIBLES)
====================================================================
cp hosts.example hosts
sed -i 's/<IP_DESTINO>/192.168.73.136/' hosts
(reemplazar 192.168.73.136 por la IP real del Host obtenida con ip -4 addr)
cat hosts

Configurar llave SSH (evita guardar claves en hosts):
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
ssh-copy-id publica@<IP_DESTINO>

Probar conectividad con Ansible:
ansible all -u publica -m ping

====================================================================
4. EJECUTAR UNICAMENTE EL ROL MOODLE
====================================================================
Validar sintaxis:
ansible-playbook moodle.yml --syntax-check

Desplegar Moodle midiendo tiempo:
time ansible-playbook moodle.yml -u publica --ask-become-pass

Alternativa con tags desde site.yml:
time ansible-playbook site.yml --tags moodle -u publica --ask-become-pass

Resultado esperado: failed=0

====================================================================
5. VERIFICACION DE MOODLE (NAVEGADOR Y SERVIDOR DESTINO)
====================================================================
Navegador: http://<IP_DESTINO>/moodle
Usuario:   admin
Clave:     Admin123!

Base de datos MariaDB:
- Base:    moodle (utf8mb4_unicode_ci)
- Usuario: moodleuser
- Clave:   moodle123

Comandos de verificacion en el Host destino (OpenSuse16.0):
sudo systemctl status apache2 mysql --no-pager
php -v
php -m | grep -E "mysqli|gd|intl|mbstring|zip|curl|soap|sodium|xml|opcache"
cat /etc/php8/conf.d/99-moodle.ini
cat /etc/apache2/conf.d/moodle.conf
mysql -u moodleuser -pmoodle123 -e "SHOW DATABASES; SELECT DEFAULT_CHARACTER_SET_NAME, DEFAULT_COLLATION_NAME FROM information_schema.SCHEMATA WHERE SCHEMA_NAME='moodle';"
ls -ldZ /srv/www/moodledata
ls -la /srv/www/htdocs/moodle/config.php
sudo crontab -u wwwrun -l
sudo firewall-cmd --list-services

====================================================================
6. RESUMEN DE ARQUITECTURA (ROL MOODLE)
====================================================================
- moodle.yml: playbook dedicado que ejecuta solo roles/moodle/.
- roles/moodle/tasks/main.yml: importa apache_php.yml, mariadb.yml y moodle.yml.
- roles/moodle/tasks/apache_php.yml: instala Apache2, PHP 8.4 y extensiones,
  configura MPM prefork, php8, rewrite, 99-moodle.ini, moodle.conf y abre
  HTTP (80) / HTTPS (443) en firewalld.
- roles/moodle/tasks/mariadb.yml: inicia MariaDB, crea BD moodle (utf8mb4) y
  usuario moodleuser con privilegios ALL.
- roles/moodle/tasks/moodle.yml: crea /srv/www/moodledata fuera del DocumentRoot,
  aplica contexto SELinux httpd_sys_rw_content_t, descarga Moodle 5.0 (compatible
  con PHP 8.4), ejecuta admin/cli/install.php (idempotente), configura cron y
  valida respuesta HTTP en /moodle/.
- ansible.cfg: optimiza tiempos con pipelining, gathering=smart, cache jsonfile
  y forks=5.
- hosts: sin usuario ni contrasena visibles e ignorado en .gitignore.

====================================================================
7. DESPLEGAR TODO EL PROYECTO (OPCIONAL: Tasks 3, 4 y 5 + Moodle)
====================================================================
ansible-galaxy collection install -r requirements.yml
time ansible-playbook site.yml -u publica --ask-become-pass
