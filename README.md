# Proyecto 2B: El Programador de Periféricos (SPI/I2C Simulado)

**Materia:** Lenguajes de Interfaz  
**Ruta 2:** Sistemas Embebidos y Automatización


## Integrantes y contribuciones

| Integrante | Contribución |
| --- | --- |
| Andrés Gustavo Soto Torres | Desarrollo del documento y documentación del proyecto. |
| Aram Gutiérrez | Desarrollo de Arduino y montaje del circuito. |

## Descripción y estructura

El proyecto consiste en simular un maestro SPI mediante un Arduino Uno con microcontrolador ATmega328P, utilizando C++ y ensamblador AVR integrado (ASM inline). La computadora envía caracteres por comunicación serie y el Arduino genera las señales de reloj, datos y selección mediante la manipulación directa de registros.

Se utilizan tres LEDs para visualizar las señales SPI en cámara lenta y un potenciómetro como sensor analógico simulado. Al finalizar la transmisión de cada byte, el Arduino lee el potenciómetro y devuelve a la computadora un valor entre 0 y 255.

La implementación actual simula SPI en modo 0, sin utilizar la biblioteca `SPI.h`. No implementa I2C ni la recepción de datos mediante MISO.

### Estructura del repositorio

```text
Proyecto-2B/
├── pc/
│   └── main.asm          # Pendiente de proporcionar
├── arduino/
│   └── main.ino          # Código del proyecto
├── docs/
│   └── diagramas/        # Documentación y evidencias
└── README.md             # Instrucciones y declaración de IA
```

## Materiales y conexiones

- Arduino Uno (ATmega328P) y cable USB.
- Tres LEDs y tres resistencias de 220 Ω o 330 Ω.
- Potenciómetro lineal B10K.
- Protoboard y cables de conexión.

| Señal | Pin | Función |
| --- | --- | --- |
| CS | 10 | Selección del periférico, activa en bajo. |
| MOSI | 11 | Transmisión de datos, bit por bit. |
| MISO | 12 | Entrada configurada, sin lectura en el código actual. |
| SCK | 13 | Señal de reloj. |
| Sensor | A0 | Lectura analógica del potenciómetro. |

Cada LED se conecta a su pin digital correspondiente (10, 11 o 13), con una resistencia en serie hacia GND. Los extremos del potenciómetro se conectan a 5 V y GND, y su terminal central a A0.

## Compilación y ejecución

1. Conectar el Arduino Uno a la computadora mediante el cable USB.
2. Abrir `arduino/main.ino` en Arduino IDE.
3. Seleccionar la placa Arduino Uno y el puerto COM correspondiente.
4. Verificar el código y subirlo al Arduino.
5. Abrir el Monitor Serie y configurar la velocidad a 9600 baudios.
6. Enviar el carácter `U` para observar la transmisión de sus ocho bits (`01010101`).
7. Observar los LEDs y consultar la lectura del potenciómetro en el Monitor Serie.

La compilación y ejecución de `pc/main.asm` quedan pendientes hasta contar con dicho archivo.

## Funcionamiento esperado

Durante el reposo, CS permanece en alto y SCK y MOSI en bajo. Al enviar un carácter, CS baja, SCK genera ocho pulsos y MOSI representa los bits del carácter, comenzando por el más significativo. Al finalizar, CS vuelve a alto y el Arduino devuelve la lectura del sensor.

| Carácter | Representación binaria esperada |
| --- | --- |
| U | `01010101` |
| A | `01000001` |
| @ | `01000000` |

Los LEDs constituyen una alternativa didáctica para observar las señales. La validación con osciloscopio o analizador lógico, la comprobación del montaje y el ajuste de la comunicación serie a los requisitos oficiales quedan pendientes. El código actual utiliza `Serial` para la comunicación con la computadora.

## Declaración de IA y prompts

Se utilizó ChatGPT para organizar la información del documento y diseñar un código para el uso del proyecto.

**Prompt principal:**

> utilizando los requerimientos del proyecto dame un código en ensamblador, toma en cuenta que usaremos leds para la demostración de las señales en vez de un osciloscopio

**Video de Demostracion**
https://drive.google.com/file/d/15hb8ClQLs_LhjrmMR2omzBCovXu-C3_7/view?usp=sharing

## Conclusión

Con este proyecto pudimos entender mejor cómo se relaciona el ensamblador con los componentes físicos de un microcontrolador. Nos pareció útil trabajar con los registros directamente porque así se puede comprender qué sucede cuando se enciende un LED, se cambia un bit o se genera un pulso de reloj. La transmisión lenta ayuda a visualizar algo que normalmente ocurre demasiado rápido para observarlo a simple vista.

También comprendimos que no basta con enviar datos: es importante sincronizarlos y comprobar que la información recibida sea correcta. Consideramos que la propuesta es una buena forma de aplicar lo visto en clase, aunque todavía es necesario comprobar el montaje, registrar las señales y ajustar la comunicación serie a los requisitos oficiales antes de dar el proyecto por terminado.
