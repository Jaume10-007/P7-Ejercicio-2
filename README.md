
**README Ejercicio 2**

```markdown
# P7 - Ejercicio 2: Grabación con micrófono I2S y reproducción por altavoz

## Descripción

Este ejercicio utiliza un micrófono MEMS INMP441 conectado por I2S para grabar audio durante 2 segundos.

Después de la grabación, el ESP32-S3 espera 2 segundos y reproduce el audio capturado en bucle mediante el amplificador I2S MAX98357A.

El programa también muestra información de depuración por el monitor serie, incluyendo una cuenta atrás antes de empezar a grabar, el progreso de la captura y el número de reproducción.

## Material utilizado

- ESP32-S3-N16R8
- Micrófono MEMS I2S INMP441
- Amplificador I2S MAX98357A
- Altavoz
- Cables Dupont
- PlatformIO / VS Code

## Conexiones del altavoz MAX98357A

```text
ESP32-S3 GPIO4 -> BCLK del MAX98357A
ESP32-S3 GPIO5 -> LRC / WS del MAX98357A
ESP32-S3 GPIO6 -> DIN / SD del MAX98357A

ESP32-S3 3V3   -> VIN / VCC del MAX98357A
ESP32-S3 GND   -> GND del MAX98357A

Altavoz +      -> salida + del MAX98357A
Altavoz -      -> salida - del MAX98357A
