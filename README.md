# Wordle de escritorio

Ejercicio de examen del CFGS **Desarrollo de Aplicaciones Multiplataforma (DAM)**, mayo de 2023.

Clon de Wordle en **Windows Forms** con **C# y .NET 6**. El proyecto de Visual Studio se llama `demoExamen`: es una práctica de interfaz de escritorio, eventos y recorrido de arrays, no una app publicada.

La interfaz está en catalán. La solución se dejó como se entregó en el examen. `Palabra` existe como modelo, pero el formulario no la usa: letras, intentos y colores viven en `Form1`.

## Cómo se juega

1. Pulsar el botón inicial y escribir la palabra secreta. Tiene que tener **5 letras**.
2. Con el teclado de la pantalla se rellena la fila activa (máximo 5 letras). `Borrar` quita la última.
3. `Enter` corrige el intento:
   - **Verde**: la letra está en esa posición.
   - **Amarillo**: la letra está en la palabra, en otra posición.
   - **Gris**: la letra no está.
4. El mismo color se copia a la tecla del teclado.
5. Si las cinco letras quedan en verde, un cuadro avisa de la victoria y de cuántos intentos ha costado. El botón de resumen pinta otra vez el tablero de colores.
6. El reinicio pregunta si se vuelve a empezar con la misma palabra.

No hay diccionario ni palabra aleatoria: la secreta la escribe quien abre el programa. Tampoco se validan letras repetidas más allá de la comparación directa del examen (una letra amarilla no descuenta cuántas veces aparece en la palabra).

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

## Qué mirar en el código

`Form1` agrupa los botones de cada fila en `ArrayButtons` y las casillas de respuesta en `ArrayComprobar`. La fila en juego es el panel cuyo `Tag` vale `"foco"`. `enter_Click` recorre esa fila, compara con `palabra_letras` y aplica el color. `introducirLetra` es el único manejador del teclado: cada tecla se suscribe en el constructor.
