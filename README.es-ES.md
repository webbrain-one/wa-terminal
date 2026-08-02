

# WA Terminal

WA Terminal es una aplicación de línea de comandos (CLI) que nos permite iniciar sesión y enviar mensajes a WhatsApp con un solo comando.

```plaintext
uso: sendwa [-h] -c {login,message} [-f] [-d DESTINATION] [-t TEXT] phone

argumentos posicionales:
  phone                 Tu número de teléfono

argumentos opcionales:
  -h, --help            muestra este mensaje de ayuda y sale

argumentos requeridos:
  -c {login,message}, --command {login,message}
                        Un comando que deseas ejecutar

argumentos opcionales de login:
  -f, --force           Si deseas forzar el inicio de sesión

argumentos requeridos de message:
  -d DESTINATION, --destination DESTINATION
                        Número de teléfono al que deseas enviar un mensaje
  -t TEXT, --text TEXT  Un mensaje que deseas enviar
```

### NOTA

- Antes de ejecutar la aplicación, asegúrate de tener geckodriver y firefox en tu path. Si no los tienes en tu variable de entorno, expórtalos antes de ejecutar el programa.
- Cuando ejecutes el comando login, esta aplicación tomará una captura de pantalla del código QR y la almacenará en la carpeta qr_codes. Así podrán escanearlo para iniciar sesión en tu nueva sesión. Después del primer inicio de sesión, no es necesario volver a iniciar sesión para enviar mensajes.
- Si te encuentras con problemas como un timeout o algo similar al enviar un mensaje, intenta iniciar sesión nuevamente con la opción `-f` para forzar la generación de una nueva sesión.
- Este paquete puede instalarse e importarse en Python. Un ejemplo de uso de este paquete se encuentra en [Telegram Bot](http://t.me/SendWaBot)
