#  Práctica de Regresión Lineal

## Librerias a utilizar

<ul>
<li>NumPy para manejo de datos</li>
<li>Matplotlib para visualización</li>
<li>Scikit-learn para el modelo</li>
<li>Pandas para los datos</li>
</ul>

<img width="524" height="229" alt="image" src="https://github.com/user-attachments/assets/a152e0e2-f7b7-456a-9bb7-c7ad0c37dc63" />

## Cargar Datos

<img width="529" height="179" alt="image" src="https://github.com/user-attachments/assets/9bb44fcc-6c9e-4006-a151-31cd1edf63f4" />
<br>
<br>
<br>

<p>
 El artículo más corto tiene 250 palabras y el más extenso 8401. Intentaremos ver con nuestra relación lineal, si hay una correlación entre la cantidad de palabras del texto y la cantidad de Shares obtenidos.
Filtrar los datos de cantidad de palabras para quedar con los registros con menos de 3500 palabras y  con los que tengan cantidad de compartidos menos a 80.000.
Graficar en azul los puntos con menos de 1808 palabras (la media) y en naranja los que tengan más de esas.


  
</p>

<br>
<br>

<img width="856" height="488" alt="image" src="https://github.com/user-attachments/assets/7dc902bf-189e-48f1-90a2-7b1f0b44eb99" />
<br>
<img width="1260" height="596" alt="image" src="https://github.com/user-attachments/assets/84b0e1ec-a5f2-4e6c-a95e-2cf9cbe1229a" />


<br>
<p>
  ¿Cuántas veces será compartido un artículo según cuántas palabras tenga?
Datos a utilizar:
</p>
<ul>
<li>Eje X → Word count</li>
<li>Eje Y → # Shares</li>
</ul>
<br>


<img width="686" height="117" alt="image" src="https://github.com/user-attachments/assets/ac588b7d-208a-43a1-a564-0163c4242e19" />

<p>
  De la ecuación de la recta y = mX + b nuestra pendiente “m” es el coeficiente. El término independiente “b”. 
</p>
<br>
<img width="747" height="590" alt="image" src="https://github.com/user-attachments/assets/3c319c58-02e3-48ea-8404-f45b06182a1c" />
<br>
<img width="782" height="186" alt="image" src="https://github.com/user-attachments/assets/645db7d7-e435-4f6d-8d65-dca37b8f5afe" />

## Conclusion 

<p>
  En esta practica utilizamos un modelo de  regresión lineal para analizar la relación entre la cantidad de palabras de un artículo  y el número de veces que es compartido . Despues de cargar,tratamos los datos y los graficamos , diferenciando artículos por encima y por debajo de la media de longitud.
Los resultados del modelo muestran que existe una tendencia lineal, representada por el coeficiente obtenido, que indica cómo varía el número de compartidos conforme aumenta la cantidad de palabras.
</p>

## Práctica de Regresión Lineal  (Con más de una variable)
<br>
<p>Ecuación de la recta:

Y = b + m1 X1 + m2 X2 + … + m(n) X(n) </p>

<p>Variables:</p>
<ul>
<li>Cantidad de palabras</li> 
<li>La suma de 3 columnas: </li> 
<ul>
  <li>La cantidad de enlaces</li>
<li>Comentarios</li>
<li>Cantidad de imágenes</li>
</ul>
</ul>

<br>
<img width="1051" height="526" alt="image" src="https://github.com/user-attachments/assets/623a445d-171b-40b4-b665-3787223ce505" />
<br>
<img width="536" height="107" alt="image" src="https://github.com/user-attachments/assets/92edf897-7b52-4545-b354-5a77746a6624" />


## Visualizar un plano en 3 Dimensiones
<img width="705" height="622" alt="image" src="https://github.com/user-attachments/assets/f9c1002c-7a77-44d2-be4f-cbed61cbed68" />








