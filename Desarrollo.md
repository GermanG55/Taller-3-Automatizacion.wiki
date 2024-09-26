# Planteamiento
Considerando que tenemos un recipiente con 3 sensores o inputs ubicados de forma vertical y somos dados de 5 outputs (Vacio, Minimo, Optimo, Superior y Error) que varían dependiendo de los sensores como se puede ver en la imagen, dado esto tenemos que plantear el resultado para cada combinación de sensores activados.

![imagen](https://github.com/user-attachments/assets/9fbb9d1a-daea-49ce-ab59-696d3384439a)

Inputs | | | Outputs |  |  |  | |
-- | -- | -- | -- | -- | -- | -- | -- |
A | B | C | Vacío | Mínimo | Optimo | Superior | Error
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
C | 1 | E | E | S | E

con esto planteamos la siguiente ya podríamos hacer la simulación en openPLC para validar que funciona correctamente y pasar a realizarlo en CodeSYS y un p
![imagen](https://github.com/user-attachments/assets/b40b1068-9b2f-4326-8bd3-c69f4fbfd74e)

# Validación




# Implementación

