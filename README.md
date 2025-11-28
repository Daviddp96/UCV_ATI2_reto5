# Reto 5

## Práctica Laboratorio(3): TDD y Pruebas Unitarias con SpringBoot

1. Principales diferencias entre subdirectorios java en main y java en test:
La diferencia fundamental es su propósito: main contiene el código fuente de producción (la lógica de la aplicación), mientras que test aloja las pruebas unitarias para validar dicha lógica. IntelliJ detecta automáticamente esta estructura estándar. Además, ambos directorios pueden incluir una carpeta resources para archivos de configuración o estáticos.

2. Diferencias entre las dependencias configuradas en el reto3 vs reto05
El cambio principal es la inclusión de dependencias de testing en el Reto 5 (como testImplementation), lo que habilita el uso de JUnit 5.

3. Actualización del Gradle
Al actualizar Gradle, los cambios más notorios fueron la modificación de las versiones de las librerías existentes y la incorporación de nuevas dependencias al archivo de configuración.

   
### EJECUCIÓN DE LOS TEST
#### ¿Qué puedes decir sobre el tiempo de ejecución de la prueba?.

El tiempo de ejecución de la prueba fue razonable e indica que las pruebas están bien optimizadas y los métodos probados son eficientes.

#### ¿Qué observas sobre el antes y después del directorio build?.
El archivo index.html cambia cada que se realiza un Run Test

#### Dirígete al directorio “reports”, ubica el index.html, y ábrelo en el navegador de tu preferencia ¿que puedes interpretar del contenido?.

Se confirmó un 100% de éxito en las pruebas, incluyendo el tiempo y el resultado individual de cada test ejecutado.

#### ¿El "análisis estático" de este código realizado previamente te permite adelantarte a los resultados?.

Si, permite la detección temprana de errores (sintaxis, variables o métodos mal declarados) antes de la ejecución. Por ejemplo, verifica la inicialización de objetos (sut) y el tipo de retorno esperado en los métodos.

#### ¿Se lograron los resultados esperados?

Efectivamente, las pruebas tuvieron un 100% de éxito porque los métodos devolvieron correctamente los valores esperados, como "Hello" o "Goodbye".

## Pongamos a fallar la prueba

El tiempo de ejecución fue de 81 ms (un poco más lento). La prueba detectó correctamente un fallo, señalando que el método sayHello ya no retorna el valor que se esperaba.
