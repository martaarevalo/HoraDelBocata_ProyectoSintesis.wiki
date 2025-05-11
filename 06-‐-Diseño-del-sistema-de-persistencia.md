## 💾 Diseño del Sistema de Persistencia

Dado que solo se requiere almacenar el **tiempo** y el **nombre de la partida**, no es necesario implementar un sistema de persistencia complejo.  
Por esta razón, se ha optado por una solución sencilla: un archivo de texto (`.txt`) que guarda los datos separados por guiones (`-`) y saltos de línea.

📄 **Ejemplo de formato:**

```
Blanca - 00:19:17
Marta - 00:04:38
Bocata lomo YA - 00:02:43
Marina - 00:04:58
Rey Hielo - 00:03:16
Juani - 00:10:05
Victor's sister - 00:01:24
Victor - 00:01:18
Jorge - 00:09:03
El Patica - 00:06:17
Salchichon - 00:01:38
```

Esta estructura permite una lectura y escritura rápida, manteniendo la simplicidad del sistema.


