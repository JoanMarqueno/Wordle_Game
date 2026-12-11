# Wordle de escritorio

Ejercicio de examen del CFGS **Desarrollo de Aplicaciones Multiplataforma (DAM)**, mayo de 2023.

Clon de Wordle en **Windows Forms** con **C# y .NET 6**. El proyecto de Visual Studio se llama `demoExamen`: es una práctica de interfaz de escritorio, eventos y recorrido de arrays, no una app publicada.

La interfaz está en catalán. La solución se dejó como se entregó en el examen. `Palabra` existe como modelo, pero el formulario no la usa: letras, intentos y colores viven en `Form1`.

## Cómo se juega

Quien abre el programa escribe la palabra secreta. No hay diccionario ni palabra aleatoria. Luego el teclado de la pantalla rellena la fila activa y Enter la corrige.

```mermaid
flowchart TD
    inicio[Pulsa el boton inicial]
    secreta[Escribe la palabra secreta]
    valida{Tiene 5 letras}
    juego[Fila activa con Tag foco]
    letra[Tecla del teclado]
    borrar[Borrar la ultima letra]
    enter[Enter]
    ganado{Cinco casillas verdes}
    aviso[Aviso de victoria y numero de intentos]
    siguiente[Pasa el foco a la fila siguiente]
    reinicio[Reinicio con la misma palabra]

    inicio --> secreta
    secreta --> valida
    valida -->|no| secreta
    valida -->|si| juego
    juego --> letra
    letra --> juego
    juego --> borrar
    borrar --> juego
    juego --> enter
    enter --> ganado
    ganado -->|si| aviso
    ganado -->|no| siguiente
    siguiente --> juego
    juego --> reinicio
    reinicio --> juego
```

Colores de cada letra, en este orden, porque así está escrito `enter_Click`:

```mermaid
flowchart TD
    letra[Letra del intento]
    sitio{Esta en la misma posicion}
    verde[Verde]
    existe{Esta en otra posicion de la palabra}
    amarillo[Amarillo]
    gris[Gris]
    tecla[La tecla del teclado copia el color]

    letra --> sitio
    sitio -->|si| verde
    sitio -->|no| existe
    existe -->|si| amarillo
    existe -->|no| gris
    verde --> tecla
    amarillo --> tecla
    gris --> tecla
```

| Color | Significado en este ejercicio |
| --- | --- |
| Verde | La letra está en esa posición |
| Amarillo | La letra está en la palabra, en otra posición |
| Gris | La letra no está |

Si las cinco casillas de la fila quedan en verde, un cuadro dice en cuántos intentos se ha ganado. El botón de resumen vuelve a pintar el tablero de colores. El reinicio pregunta si se empieza otra vez con la misma palabra.

El examen no descuenta letras repetidas: una letra puede quedar amarilla aunque en la palabra secreta ya se haya usado en otra casilla.

## Qué hay en el formulario

Cinco filas. Cada una tiene cinco botones para escribir y cinco casillas de respuesta. La fila en juego es el panel cuyo `Tag` vale `"foco"`. Todas las teclas comparten el manejador `introducirLetra`.

```mermaid
flowchart LR
    subgraph form [Form1]
        teclado[Teclado]
        filas[ArrayButtons]
        colores[ArrayComprobar]
        foco[Panel con Tag foco]
    end
    secreto[palabra_letras]
    modelo[Palabra sin usar]

    teclado -->|introducirLetra| filas
    foco --> filas
    filas -->|enter_Click| colores
    secreto --> colores
    colores -->|mismo color| teclado
    modelo -.->|no se instancia| form
```

`contador` es la siguiente casilla libre de la fila, de 0 a 4. `contadorPaneles` dice qué fila tiene el foco. `oportunidades` cuenta las veces que se ha pulsado Enter.

## Stack

- C# / .NET 6 (`net6.0-windows`)
- Windows Forms
- Un único formulario (`Form1`) más la clase sin usar `Palabra`

## Cómo ejecutarlo

Hace falta Windows (Windows Forms no corre en macOS ni en Linux) y el SDK de .NET 6, o Visual Studio con la carga de escritorio .NET.

```bash
dotnet run
```

También se puede abrir `demoExamen.sln` y pulsar iniciar.
