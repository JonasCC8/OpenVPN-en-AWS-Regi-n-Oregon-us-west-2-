# 🔐 OpenVPN en AWS (EC2) – Implementación Paso a Paso

Despliegue de un servidor OpenVPN en AWS utilizando una instancia EC2 con Ubuntu, permitiendo acceso seguro a una red privada mediante túneles VPN cifrados.

---

# 🏗 Arquitectura

<p align="center">
  <img src="openvpn-architecture.png" width="900">
</p>

---

# 🎯 Objetivo

Implementar un servidor VPN seguro en AWS para:

* Acceso remoto a recursos privados
* Seguridad en conexiones externas
* Protección de tráfico mediante cifrado
* Simulación de entorno empresarial

---

# 🧰 Requisitos

* Cuenta AWS
* Par de llaves (.pem)
* Cliente SSH
* Cliente OpenVPN (Windows/Linux)

---

# ☁️ 1. Creación de instancia EC2

Configuración recomendada:

* AMI: Ubuntu Server 22.04
* Tipo: t2.micro (Free Tier)

Security Group:

| Puerto | Protocolo | Uso     |
| ------ | --------- | ------- |
| 22     | TCP       | SSH     |
| 1194   | UDP       | OpenVPN |

---

# 🔐 2. Conexión a la instancia

```bash
ssh -i key.pem ubuntu@<IP_PUBLICA>
```

---

# ⚙️ 3. Instalación de OpenVPN

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl -y

curl -O https://raw.githubusercontent.com/angristan/openvpn-install/master/openvpn-install.sh
chmod +x openvpn-install.sh

sudo ./openvpn-install.sh
```

---

# 🧾 4. Configuración del instalador

Seleccionar:

* IP pública de la instancia
* Protocolo: UDP
* Puerto: 1194
* DNS: 1.1.1.1 o default
* Nombre del cliente (ejemplo: client1)

Al finalizar se generará:

```bash
/root/client1.ovpn
```

---

# 📥 5. Descargar archivo de configuración

Desde tu máquina local:

```bash
scp -i key.pem ubuntu@<IP_PUBLICA>:/root/client1.ovpn .
```

---

# 💻 6. Conexión desde cliente

1. Instalar OpenVPN Client
2. Importar archivo `.ovpn`
3. Conectarse

---

# 🔍 7. Validación

```bash
curl ifconfig.me
```

Debe mostrar la IP pública de la instancia EC2.

---

# 🔐 Buenas Prácticas

* Restringir SSH solo a tu IP
* Usar autenticación por llave (no password)
* Rotar certificados periódicamente
* Cambiar puerto por defecto si es necesario
* Mantener sistema actualizado

---

# 📊 Casos de Uso

* Acceso remoto seguro a servidores
* Administración de infraestructura privada
* Simulación de entorno corporativo
* Protección en redes públicas

---

# 🧹 Limpieza

* Eliminar instancia EC2
* Eliminar Security Groups
* Revocar llaves si es necesario

---

# 🚀 Resultado

✔ VPN funcional en AWS
✔ Conexión segura cifrada
✔ Acceso remoto controlado
✔ Implementación reproducible

---

# 📫 Autor

Jonas Carrillo Carballo
Cloud Infrastructure & SRE Engineer


