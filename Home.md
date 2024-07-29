# Goldendog Linux - Scripts

## Descripción

Estos scripts ayudan a gestionar nuestro sistema operativo basado en Debian.

## Scripts

### check_memory.sh

Este script verifica el uso de la memoria RAM y swap. Si el uso de la RAM supera el 80% o el uso de la swap supera el 50%, ejecuta los comandos `swapoff -a` y `sudo swapon -a`.

### Ejecución automática en cron

- chmod +x check_memory.sh
- crontab -e
- */5 * * * * /ruta/a/tu/script/check_memory.sh

### increase_swap.sh

Este script desactiva el archivo swap actual, crea uno nuevo de 4GB, y lo activa. (Recuerda que puedes ampliar el archivo swap al tamaño que consideres necesario)

### Cómo usar el script

- chmod +x increase_swap.sh
- sudo ./increase_swap.sh

### actualizar_sistema.sh

Este script actualiza el índice de paquetes, actualiza los paquetes instalados, limpia los paquetes obsoletos y  registra la fecha y hora de la actualización en un archivo de log.

### Ejecución automática en cron

- sudo chmod +x /usr/local/bin/actualizar_sistema.sh
- crontab -e
- 0 2 * * * /usr/local/bin/actualizar_sistema.sh

### Actualizaciones

- `Actualizaciones.md`
  
## Contribución

Las contribuciones son bienvenidas. Si deseas contribuir al proyecto, sigue estos pasos:

1. Haz un fork del repositorio.
2. Clona tu fork en tu máquina local.
3. Crea una nueva rama para tu contribución (`git checkout -b feature/nueva-funcionalidad`).
4. Realiza tus cambios y haz commits (`git commit -am 'Agrega nueva funcionalidad'`).
5. Haz push a tu rama (`git push origin feature/nueva-funcionalidad`).
6. Abre un pull request en GitHub.

## Licencia

Este proyecto está licenciado bajo la [Licencia Pública General de GNU, versión 3 (GNU GPLv3)](LICENSE).

## Autor

**Ricardo Rosero**  
Email: rrosero2000@gmail.com  
GitHub: [rr-n4p5t3r](https://github.com/rr-n4p5t3r)

## Invítame un café:

<div id="badges">
  <a href="https://www.buymeacoffee.com/elblogden4p5t3r" target="_blank">
    <img src="https://img.shields.io/badge/buymeacoffee-yellow?style=for-the-badge&logo=buymeacoffee&logoColor=white" alt="LinkedIn Badge"/>
  </a>
</div>

