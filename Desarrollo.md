# Planteamiento
Considerando que tenemos un recipiente con 3 sensores o inputs ubicados de forma vertical y somos dados de 5 outputs (Vacio, Minimo, Optimo, Superior y Error) que varían dependiendo de los sensores como se puede ver en la imagen, dado esto tenemos que plantear el resultado para cada combinación de sensores activados.

![imagen](https://github.com/user-attachments/assets/9fbb9d1a-daea-49ce-ab59-696d3384439a)

Inputs | | | Outputs |  |  |  | |
-- | -- | -- | -- | -- | -- | -- | -- |
A | B | C | Vacío | Mínimo | Optimo | Exceso | Error
0 | 0 | 0 | 1 | 0 | 0 | 0 | 0
0 | 0 | 1 | 0 | 0 | 0 | 0 | 1
0 | 1 | 0 | 0 | 0 | 0 | 0 | 1
0 | 1 | 1 | 0 | 0 | 0 | 0 | 1
1 | 0 | 0 | 0 | 1 | 0 | 0 | 0
1 | 0 | 1 | 0 | 0 | 0 | 0 | 1
1 | 1 | 0 | 0 | 0 | 1 | 0 | 0
1 | 1 | 1 | 0 | 0 | 0 | 1 | 0

Luego de haber definido todas las entradas y sus salidas, realizamos un mapa de Karnaugh de 3 variables en el cual podemos simplificar el error en 2 ocasiones, cuando AB = 01 independiente de C y cuando a BC = 01 independiente de A y con esto podemos ver que (~A AND B) OR (~B AND C) son iguales al error.

  |   | AB | AB | AB | AB
-- | -- | -- | -- | -- | --
  |   | 00 | 01 | 11 | 10
C | 0 | V | E | O | M
C | 1 | E | E | Ex | E

con esto planteamos la siguiente ya podríamos hacer la simulación en openPLC para validar que funciona correctamente y pasar a realizarlo en CodeSYS y un prototipo en Arduino.

![imagen](https://github.com/user-attachments/assets/b40b1068-9b2f-4326-8bd3-c69f4fbfd74e)

# Validación
cuando ABC es igual a 000 el resultado debería ser "Vacio" y coincide con lo mostrado en la simulación.

![imagen](https://github.com/user-attachments/assets/3b708802-9c4e-4e75-bb50-4d8f6956de3f)

cuando ABC es igual a 001 el resultado debería ser "Error" y coincide con lo mostrado en la simulación.

![imagen](https://github.com/user-attachments/assets/5005a00a-2988-4f06-ae8f-8c3b01dbd1bd)

cuando ABC es igual a 010 el resultado debería ser "Error" y coincide con lo mostrado en la simulación.

![imagen](https://github.com/user-attachments/assets/c60c483b-8795-477b-92e4-cac87a70157c)

cuando ABC es igual a 011 el resultado debería ser "Error" y coincide con lo mostrado en la simulación.

![imagen](https://github.com/user-attachments/assets/23fd0c87-94e3-4afd-b2fe-578d20aae4a8)

cuando ABC es igual 100 el resultado debería ser "Mini" y coincide con lo mostrado en la simulación.

![imagen](https://github.com/user-attachments/assets/ab136680-95fb-4765-a7f7-8acb12f21e13)

cuando ABC es igual a 101 el resultado debería ser "Error" y coincide con lo mostrado en la simulación.

![imagen](https://github.com/user-attachments/assets/87b54dd5-dacc-4985-8e68-73b68f40cb8d)

cuando ABC es igual a 110 el resultado debería ser "Ok" y coincide con lo mostrado en la simulación.

![imagen](https://github.com/user-attachments/assets/74f2fd04-3a33-46c1-8fe3-e155aec66de5)

cuando ABC es igual a 111 el resultado debería ser "Exceso" y coincide con lo mostrado en la simulación.

![imagen](https://github.com/user-attachments/assets/c8b43c04-b39a-4325-81a5-c37f943407f6)

# Implementación
## Prototipo
Para simular el funcionamiento usamos un dip switch de 4 posiciones y usamos las primeras 3 entradas como los sensores y 5 leds para ilustrar el estado como se puede ver en la imagen.
![imagen](https://github.com/user-attachments/assets/b756e05a-aa86-4189-bc78-af5df2facc70)
