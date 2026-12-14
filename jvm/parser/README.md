# Servicio `parser`

Parseo COBOL con COPY, SQL embebido y CICS. Devuelve la representación intermedia en JSON con anclas a archivo y líneas físicas originales, también dentro de los COPY. Tolerante a errores: un hueco no invalida el resto del programa.

Se implementa en el hito 2 con el parser elegido en la comparativa y se completa en el hito 3. El contrato de entrada y salida es propio y versionado, para poder cambiar de parser sin tocar el resto de la aplicación.
