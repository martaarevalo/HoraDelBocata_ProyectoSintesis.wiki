Pasos detallados para instalar, configurar y ejecutar el proyecto desde cero:
1. Requisitos previos
2. Instalación
3. Configuración
4. Ejecución


### 🔗 Versión Web

Juega directamente desde tu navegador:

➡️ [https://horadelbocata.ieti.site/](https://horadelbocata.ieti.site/)

---

### 💻 Jugar en Local

Si prefieres ejecutar el juego en tu propio equipo, sigue estos pasos:

1. **Requisitos**: Asegúrate de tener instalado PHP u otra herramienta para levantar un servidor local (como Python o Node.js).

2. **Clona el repositorio**:
   ```bash
   git clone https://github.com/casiopea512/HoraDelBocata_ProyectoSintesis.git
   cd HoraDelBocata_ProyectoSintesis
   ```
3. **Levanta un servidor**:
   - Usando PHP:
        ```bash
        php -S localhost:8080
        ```
    - Usando Python 3::
        ```bash
        python3 -m http.server 8080
        ```
4. Modifica el archivo gameOver.php para permitir que funcione correctamente en local:
   - Comenta la línea 3, que controla el acceso:
        ```php
        if (!isset($_SERVER['HTTP_REFERER']) || strpos($_SERVER['HTTP_REFERER'], 'https://horadelbocata.ieti.site') === false) {
        ```
   - Descomenta la línea 2, que habilita el acceso local:
        ```php
        if (!isset($_SERVER['HTTP_REFERER']) || strpos($_SERVER['HTTP_REFERER'], 'localhost') === false) {
        ```

5. Abre el juego en tu navegador:
    ```bash
    http://localhost:8080/
    ```