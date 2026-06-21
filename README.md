🏗️ Arquitectura
OS: Ubuntu 24.04 LTS
Gestor de Contenedores: Docker & Docker Compose
Reverse Proxy & SSL: Nginx Proxy Manager (Let's Encrypt)
DNS: DuckDNS
🔒 Seguridad Implementada (Server Hardening)
✅ Autenticación por SSH Keys (Deshabilitado login por contraseña).
✅ Firewall (UFW): Puertos 22, 80, 443 abiertos. Todo lo demás denegado.
✅ Protección Anti-Brute Force: Fail2Ban configurado (Baneo tras 3 intentos).
✅ Actualizaciones de seguridad automáticas (Unattended Upgrades).
✅ Aislamiento de aplicaciones mediante contenedores Docker.
💾 Disaster Recovery (Recuperación ante desastres)
Estrategia de respaldo basada en Snapshots del servidor.
Capacidad de restauración completa de la infraestructura en menos de 2 minutos ante una caída masiva.
🌐 Dominios Desplegados (Prueba en vivo)
Todos los dominios cuentan con certificado SSL (HTTPS) activo:

https://jesus-tarjetas.duckdns.org/
https://jesus-portafolio.duckdns.org/

🚀 Cómo levantar este servidor desde cero
Instalar Docker: curl -fsSL https://get.docker.com | sh
Ejecutar script de Hardening (UFW + Fail2ban).
Desplegar Nginx Proxy Manager vía Docker Compose.

El servidor lo mantengo apagado por costos , pero se levanta en menos de un minuto con hetzner 
Mi dominio de mi pagina es 
https://jesusjuarez.com/
