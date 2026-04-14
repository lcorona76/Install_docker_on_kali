# Instalar docker en kali

Instalar Docker en Kali Linux es un proceso directo porque se encuentra disponible en los repositorios oficiales bajo el nombre de paquete docker.io. Es importante usar este nombre específico, ya que el paquete llamado simplemente "docker" en Kali se refiere a otra herramienta no relacionada con contenedores. 
Kali Linux

Aquí tienes los pasos detallados para realizar la instalación:

#### 1. Actualizar el sistema
Antes de comenzar, asegúrate de que tu lista de paquetes esté al día para evitar conflictos de versiones. 
```bash
sudo apt update && sudo apt upgrade -y
```
#### 2. Instalar Docker
Ejecuta el siguiente comando para instalar el motor de Docker y sus dependencias: 

```bash
sudo apt install -y docker.io
```
#### 3. Iniciar y habilitar el servicio
Una vez instalado, debes iniciar el servicio de Docker y configurarlo para que arranque automáticamente con el sistema: 

```bash
sudo systemctl enable docker --now
```
(Puedes verificar que está funcionando correctamente con el comando sudo systemctl status docker) 

#### 4. Configurar permisos (Opcional) 
Por defecto, Docker requiere privilegios de sudo. Si prefieres ejecutar comandos de Docker con tu usuario normal, añádelo al grupo docker: 

``` bash
sudo usermod -aG docker $USER
```
Nota: Para que este cambio surta efecto, deberás cerrar sesión y volver a entrar o reiniciar el sistema. 

#### 5. Verificar la instalación
Prueba que todo esté en orden ejecutando el contenedor de prueba oficial: 

```bash
sudo docker run hello-world
```
Para más detalles técnicos o solución de problemas, puedes consultar la documentación oficial de Kali Linux sobre Docker.
