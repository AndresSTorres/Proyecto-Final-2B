# Proyecto 2B: El Programador de Periféricos (SPI/I2C Simulado)

**Materia:** Lenguajes de Interfaz  
**Ruta 2:** Sistemas Embebidos y Automatización


## Integrantes y contribuciones

| Integrante | Contribución |
| --- | --- |
| Andrés Gustavo Soto Torres | Desarrollo del documento y documentación del proyecto. |
| Aram Gutiérrez Alcantar | Desarrollo de Arduino y montaje del circuito. |

## Descripción y estructura

El proyecto consiste en simular un maestro SPI mediante un Arduino Uno con microcontrolador ATmega328P, utilizando C++ y ensamblador AVR integrado (ASM inline). La computadora envía caracteres por comunicación serie y el Arduino genera las señales de reloj, datos y selección mediante la manipulación directa de registros.

Se utilizan tres LEDs para visualizar las señales SPI en cámara lenta y un potenciómetro como sensor analógico simulado. Al finalizar la transmisión de cada byte, el Arduino lee el potenciómetro y devuelve a la computadora un valor entre 0 y 255.

La implementación actual simula SPI en modo 0, sin utilizar la biblioteca `SPI.h`. No implementa I2C ni la recepción de datos mediante MISO.

### Estructura del repositorio

```text
Proyecto-2B/
├── pc/
│   └── main.asm          
; =============================================================================
; Cliente Serial x64 para Proyecto SPI Dual (Windows API -> UART 9600)
; Compatible con Visual Studio (MASM x64) y UASM64
; Enlazar con: kernel32.lib  |  Subsistema: Console  |  Entry: main
; =============================================================================
OPTION CASEMAP:NONE

EXTERN GetStdHandle:PROC
EXTERN WriteConsoleA:PROC
EXTERN ReadConsoleA:PROC
EXTERN CreateFileA:PROC
EXTERN GetCommState:PROC
EXTERN SetCommState:PROC
EXTERN SetCommTimeouts:PROC
EXTERN WriteFile:PROC
EXTERN ReadFile:PROC
EXTERN CloseHandle:PROC
EXTERN Sleep:PROC
EXTERN ExitProcess:PROC

STD_INPUT_HANDLE     EQU -10
STD_OUTPUT_HANDLE    EQU -11
GENERIC_READ         EQU 80000000h
GENERIC_WRITE        EQU 40000000h
OPEN_EXISTING        EQU 3
INVALID_HANDLE_VALUE EQU -1
NOPARITY             EQU 0
ONESTOPBIT           EQU 0

.data
    szTitle      db "=== Cliente SPI x64 (Windows API -> UART 9600 -> Arduino AVR) ===", 13, 10, 0
    szPromptPort db "Ingresa el puerto COM (ej. COM3): ", 0
    szConnected  db "Puerto abierto a 9600 baud. Esperando reinicio del Arduino...", 13, 10, 0
    szPromptTx   db 13, 10, "Escribe caracter(es) a enviar (Enter vacio para salir): ", 0
    szRxPrefix   db "Arduino -> ", 0
    szErrOpen    db "ERROR: No se pudo abrir el puerto. Cierra el Monitor Serie de Arduino IDE.", 13, 10, 0
    szErrCfg     db "ERROR: No se pudo configurar el puerto a 9600 baudios.", 13, 10, 0
    szPrefix     db "\\.\", 0

    ; Estructura DCB (28 bytes reales, reservamos 64 por seguridad)
    dcbSerial    db 64 dup(0)

    ; Estructura COMMTIMEOUTS (ms): ReadInterval, ReadMult, ReadConst, WriteMult, WriteConst
    commTimeouts dd 50, 10, 400, 10, 50

.data?
    hStdIn       dq ?
    hStdOut      dq ?
    szPortInput  db 32 dup(?)
    szPortFull   db 48 dup(?)
    szTxBuffer   db 128 dup(?)
    szRxBuffer   db 256 dup(?)

.code

; -----------------------------------------------------------------------------
; PrintString: Imprime una cadena terminada en 0 (RCX = puntero a cadena)
; -----------------------------------------------------------------------------
PrintString PROC
    push rsi
    sub rsp, 40h                ; Alineacion de pila a 16 bytes + shadow space

    mov rsi, rcx
    xor r8d, r8d
len_loop:
    cmp byte ptr [rsi + r8], 0
    je len_done
    inc r8d
    jmp len_loop
len_done:
    mov rcx, hStdOut
    mov rdx, rsi
    lea r9, [rsp + 38h]
    mov qword ptr [rsp + 20h], 0
    call WriteConsoleA

    add rsp, 40h
    pop rsi
    ret
PrintString ENDP

; -----------------------------------------------------------------------------
; main: Punto de entrada principal
; -----------------------------------------------------------------------------
main PROC
    push rdi                    ; RDI almacenara hSerial
    push rsi
    push rbx
    sub rsp, 60h                ; Pila alineada a 16 bytes + argumentos en stack

    ; 1. Obtener handles de consola (entrada y salida estandar)
    mov ecx, STD_INPUT_HANDLE
    call GetStdHandle
    mov hStdIn, rax

    mov ecx, STD_OUTPUT_HANDLE
    call GetStdHandle
    mov hStdOut, rax

    lea rcx, szTitle
    call PrintString

    ; 2. Pedir nombre del puerto COM y construir "\\.\COMx"
    lea rcx, szPromptPort
    call PrintString

    mov rcx, hStdIn
    lea rdx, szPortInput
    mov r8d, 30
    lea r9, [rsp + 38h]
    mov qword ptr [rsp + 20h], 0
    call ReadConsoleA

    ; Copiar prefijo "\\.\" en szPortFull
    lea rsi, szPrefix
    lea rdi, szPortFull
copy_prefix:
    mov al, byte ptr [rsi]
    test al, al
    jz copy_port_name
    mov byte ptr [rdi], al
    inc rsi
    inc rdi
    jmp copy_port_name_next
copy_port_name_next:
    jmp copy_prefix

copy_port_name:
    lea rsi, szPortInput
copy_port_loop:
    mov al, byte ptr [rsi]
    cmp al, 13                  ; Ignorar CR ('\r')
    je port_done
    cmp al, 10                  ; Ignorar LF ('\n')
    je port_done
    test al, al
    je port_done
    mov byte ptr [rdi], al
    inc rsi
    inc rdi
    jmp copy_port_loop
port_done:
    mov byte ptr [rdi], 0

    ; 3. Abrir puerto serial con CreateFileA("\\.\COMx", ...)
    lea rcx, szPortFull
    mov edx, GENERIC_READ or GENERIC_WRITE
    xor r8d, r8d                ; dwShareMode = 0 (acceso exclusivo)
    xor r9d, r9d                ; lpSecurityAttributes = NULL
    mov qword ptr [rsp + 20h], OPEN_EXISTING
    mov qword ptr [rsp + 28h], 0
    mov qword ptr [rsp + 30h], 0
    call CreateFileA

    cmp rax, INVALID_HANDLE_VALUE
    je error_open_port
    mov rdi, rax                ; RDI = hSerial

    ; 4. Configurar 9600 baudios, 8 bits de datos, sin paridad, 1 bit de parada
    lea rax, dcbSerial
    mov dword ptr [rax], 28     ; DCBlength = sizeof(DCB)

    mov rcx, rdi
    lea rdx, dcbSerial
    call GetCommState
    test eax, eax
    jz error_cfg_port

    lea rax, dcbSerial
    mov dword ptr [rax + 4], 9600       ; BaudRate = 9600
    mov byte ptr [rax + 18], 8          ; ByteSize = 8
    mov byte ptr [rax + 19], NOPARITY   ; Parity = 0
    mov byte ptr [rax + 20], ONESTOPBIT ; StopBits = 0

    mov rcx, rdi
    lea rdx, dcbSerial
    call SetCommState
    test eax, eax
    jz error_cfg_port

    ; 5. Configurar tiempos de espera (timeouts) del puerto serial
    mov rcx, rdi
    lea rdx, commTimeouts
    call SetCommTimeouts

    ; 6. Esperar 2 segundos a que el Arduino complete su auto-reset
    lea rcx, szConnected
    call PrintString
    mov ecx, 2000
    call Sleep

    ; 7. Bucle interactivo: leer teclado -> enviar por UART -> leer respuesta
interactive_loop:
    lea rcx, szPromptTx
    call PrintString

    mov rcx, hStdIn
    lea rdx, szTxBuffer
    mov r8d, 120
    lea r9, [rsp + 38h]
    mov qword ptr [rsp + 20h], 0
    call ReadConsoleA

    ; Calcular longitud real sin '\r' ni '\n'
    mov ebx, dword ptr [rsp + 38h]
trim_loop:
    test ebx, ebx
    jz exit_program             ; Enter vacio -> cerrar programa
    lea rsi, szTxBuffer
    mov al, byte ptr [rsi + rbx - 1]
    cmp al, 10
    je trim_dec
    cmp al, 13
    je trim_dec
    jmp send_bytes
trim_dec:
    dec ebx
    jmp trim_loop

send_bytes:
    ; Enviar caracteres al Arduino por UART (WriteFile)
    mov rcx, rdi                ; hSerial
    lea rdx, szTxBuffer         ; lpBuffer
    mov r8d, ebx                ; nNumberOfBytesToWrite
    lea r9, [rsp + 38h]         ; lpNumberOfBytesWritten
    mov qword ptr [rsp + 20h], 0
    call WriteFile

    ; Leer confirmacion enviada por el Arduino (ReadFile)
    mov rcx, rdi
    lea rdx, szRxBuffer
    mov r8d, 250
    lea r9, [rsp + 38h]         ; lpNumberOfBytesRead
    mov qword ptr [rsp + 20h], 0
    call ReadFile

    mov eax, dword ptr [rsp + 38h]
    test eax, eax
    jz interactive_loop

    lea rsi, szRxBuffer
    mov byte ptr [rsi + rax], 0 ; Terminar cadena recibida en 0

    lea rcx, szRxPrefix
    call PrintString
    lea rcx, szRxBuffer
    call PrintString

    jmp interactive_loop

error_open_port:
    lea rcx, szErrOpen
    call PrintString
    jmp done_no_close

error_cfg_port:
    lea rcx, szErrCfg
    call PrintString

exit_program:
    mov rcx, rdi
    call CloseHandle

done_no_close:
    add rsp, 60h
    pop rbx
    pop rsi
    pop rdi

    xor ecx, ecx
    call ExitProcess
main ENDP

END

├── arduino/
│   └── main.ino          // =============================================================================
// Maestro SPI Modo 0 en Ensamblador AVR (ATmega328P / Arduino Uno)
// Pines SPI en PORTB:
//   Pin 10 (PB2) -> CS   (Chip Select, activo en BAJO)
//   Pin 11 (PB3) -> MOSI (Dato serial, MSB primero)
//   Pin 13 (PB5) -> SCK  (Reloj SPI Modo 0: CPOL=0, CPHA=0)
//   Pin A0       -> Potenciometro para controlar la subrutina retardo
// =============================================================================

// Definimos las direcciones de I/O de DDRB y PORTB para usarlas por nombre en ASM
asm(
  ".equ DDRB,  0x04 \n\t"
  ".equ PORTB, 0x05 \n\t"
);

// __attribute__((noinline)) evita duplicar etiquetas al compilar en avr-gcc
void __attribute__((noinline)) enviarByteSPI(uint8_t dato, uint8_t velocidad) {
  asm volatile(
    // 1. Iniciar trama SPI: bajar CS (Pin 10 / PB2) a 0V
    "cbi   PORTB, 2      \n\t"

    // 2. Preparar contador de 8 bits
    "ldi   r17, 8        \n\t"

    "ciclo_bit:          \n\t"
    "mov   r18, %[val]   \n\t"  // Copiar byte actual a r18
    "andi  r18, 0x80     \n\t"  // Mascara 0x80: aislar el bit mas significativo (bit 7)
    "breq  es_cero       \n\t"  // Si el resultado es 0, saltar a es_cero

    // --- Bit es 1: poner MOSI (Pin 11 / PB3) en ALTO (5V) ---
    "sbi   PORTB, 3      \n\t"
    "rjmp  pulso_reloj   \n\t"

    "es_cero:            \n\t"
    // --- Bit es 0: poner MOSI (Pin 11 / PB3) en BAJO (0V) ---
    "cbi   PORTB, 3      \n\t"

    "pulso_reloj:        \n\t"
    // --- Sincronizacion SPI Modo 0 en SCK (Pin 13 / PB5) ---
    "sbi   PORTB, 5      \n\t"  // Flanco de subida: SCK = 1 (5V), valida bit en MOSI
    "rcall retardo       \n\t"  // Mantiene SCK en alto (50% del ciclo)
    "cbi   PORTB, 5      \n\t"  // Flanco de bajada: SCK = 0 (0V)
    "rcall retardo       \n\t"  // Pausa en bajo (50% del ciclo) antes de cambiar MOSI

    "lsl   %[val]        \n\t"  // Desplazar siguiente bit hacia el bit 7 (MSB)
    "dec   r17           \n\t"  // Decrementar contador de bits
    "brne  ciclo_bit     \n\t"  // Repetir hasta completar los 8 bits

    // 3. Finalizar trama SPI: limpiar MOSI y subir CS (Pin 10) a reposo (5V)
    "cbi   PORTB, 3      \n\t"
    "sbi   PORTB, 2      \n\t"
    "rjmp  fin_spi       \n\t"  // Saltar por encima de la subrutina retardo

    // -------------------------------------------------------------------------
    // Subrutina retardo: bucles anidados controlados por potenciometro A0
    // -------------------------------------------------------------------------
    "retardo:            \n\t"
    "mov   r19, %[vel]   \n\t"  // Bucle externo: valor escalado de A0 (1 a 255)
    "bucle_ext:          \n\t"
    "ldi   r20, 40       \n\t"  // Bucle intermedio
    "bucle_med:          \n\t"
    "ldi   r21, 255      \n\t"  // Bucle interno
    "bucle_int:          \n\t"
    "dec   r21           \n\t"
    "brne  bucle_int     \n\t"
    "dec   r20           \n\t"
    "brne  bucle_med     \n\t"
    "dec   r19           \n\t"
    "brne  bucle_ext     \n\t"
    "ret                 \n\t"  // Volver a la linea siguiente de rcall retardo

    "fin_spi:            \n\t"

    : [val] "+r" (dato)
    : [vel] "r"  (velocidad)
    : "r17", "r18", "r19", "r20", "r21"
  );
}

void setup() {
  Serial.begin(9600);

  // Configurar pines 10 (PB2), 11 (PB3) y 13 (PB5) como salidas en DDRB
  // Estado inicial de reposo SPI Modo 0: CS = 1 (5V), MOSI = 0 (0V), SCK = 0 (0V)
  asm volatile(
    "sbi DDRB,  2 \n\t"   // Pin 10 (CS)   -> salida
    "sbi DDRB,  3 \n\t"   // Pin 11 (MOSI) -> salida
    "sbi DDRB,  5 \n\t"   // Pin 13 (SCK)  -> salida
    "sbi PORTB, 2 \n\t"   // CS en ALTO (reposo)
    "cbi PORTB, 3 \n\t"   // MOSI en BAJO
    "cbi PORTB, 5 \n\t"   // SCK en BAJO (CPOL = 0)
  );
}

void loop() {
  if (Serial.available() > 0) {
    uint8_t byteRecibido = (uint8_t)Serial.read();

    // Leer potenciometro A0 (10 bits: 0-1023) y escalar a 8 bits (0-255) con >> 2
    uint8_t velocidad = (uint8_t)(analogRead(A0) >> 2);
    if (velocidad < 1) {
      velocidad = 1;      // Evita subdesbordamiento (0 -> 255) en dec r19
    }

    // Confirmar recepcion al cliente de Windows antes del retardo visual
    Serial.print("SPI TX -> '");
    Serial.print((char)byteRecibido);
    Serial.print("' (0x");
    Serial.print(byteRecibido, HEX);
    Serial.println(")");

    // Transmitir los 8 bits por SPI en ensamblador AVR
    enviarByteSPI(byteRecibido, velocidad);
  }
}
├── docs/
│   └── diagramas/        Cómo compilar y ejecutar

PC (Windows)

Opción A: Desde Visual Studio (MASM x64)

Abrir el proyecto vacío de C++ configurado en plataforma x64 con dependencias de compilación MASM activadas.

En Propiedades del proyecto -> Vinculador, verificar: Subsistema Consola, Punto de entrada main y dependencia kernel32.lib.

Compilar (Ctrl + Shift + B) y ejecutar (F5), cerrando previamente el Monitor Serie de Arduino IDE.

Opción B: Desde consola (UASM64 + GoLink)

uasm64 -win64 pc/main.asm
GoLink.exe main.obj kernel32.dll /fo main.exe /console /entry main
main.exe
└── README.md             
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

**Codigos utilizados**


**Video de Demostracion**
https://drive.google.com/file/d/15hb8ClQLs_LhjrmMR2omzBCovXu-C3_7/view?usp=sharing

## Conclusión

Con este proyecto pudimos entender mejor cómo se relaciona el ensamblador con los componentes físicos de un microcontrolador. Nos pareció útil trabajar con los registros directamente porque así se puede comprender qué sucede cuando se enciende un LED, se cambia un bit o se genera un pulso de reloj. La transmisión lenta ayuda a visualizar algo que normalmente ocurre demasiado rápido para observarlo a simple vista.

También comprendimos que no basta con enviar datos: es importante sincronizarlos y comprobar que la información recibida sea correcta. Consideramos que la propuesta es una buena forma de aplicar lo visto en clase, aunque todavía es necesario comprobar el montaje, registrar las señales y ajustar la comunicación serie a los requisitos oficiales antes de dar el proyecto por terminado.
