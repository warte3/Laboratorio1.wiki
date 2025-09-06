**1.**

**A.** **Determine si se trata de un problema de clasificación o regresión.**
**Justifique su respuesta e indique claramente el target (variable**
**objetivo).**

Es un problema de regresión porque se busca predecir una valor, no una categoría, el target es el gasto calórico de una persona 'Calories'.

**B.** **Clasifique las características en tipos de variables (numéricas,**
**categóricas, binarias, ordinales, etc.).**

id:  Categórica (Nominal).

Sex: Categórica (Binaria).

Age: Numérica (Discreta).

Height: Numérica (Continua).

Weight: Numérica (Continua).

Duration: Numérica (Continua).

Heart_Rate: Numérica (Continua).

Body_temp: Numérica (Continua).

**C.** **Investigue y explique el protocolo de adquisición y/o generación de**
**datos que siguieron los investigadores.**

 Los datos del dataset se generaron de manera sistemática mediante un modelo de aprendizaje profundo entrenado con el conjunto de datos 'Calories Burnt Prediction Dataset', a los datos se le modifico matices estadísticos para generar dificultades y evitar el overfitting.

**4.**

 **B.** 

**¿Cuál modelo tuvo mejor desempeño?**

El modelo con mejor desempeño fue el de DNN, teniendo el menor MSE(13.72) y el mejor r2(0.996) en training.

**¿Alguno presentó overfitting o underfitting? ¿Cómo lo
detectó?**


-Con la comparacion de las metricas entre training y validation se determino ninguno de los modelos presento overfitting ni underfittig debido a que la diferencia entre los datos de train y de val es muy pequeña y a que el r2 en train y en val fue alto.


**¿Cuál seleccionaría para producción y por qué?**


Para producción elegiría el DNN debido a que es el modelo que obtuvo el MSE mas bajo y el r2 mas alto, lo que significa que sus predicciones son mas precisas, y fue el que tuvo la menor diferencia entre training y validation. 


**5.**

**A.** **¿El resultado tiene sentido?**

Al comparar la predicción con los resultados de otros valores, la predicción esta entre los resultados normales.

**B.** **¿Qué pasaría si modificara una o más variables de la muestra?**

Las modificaciones de las variables se hicieron con los valores mínimos y máximos de los datos con los que entreno el modelo.

-Al modificar la variable sex individualmente el gasto calórico cuando la variable era male fue mayor que cuando la variable era female. 

-Al modificar la variable age individualmente se descubrió que a mayor edad el modelo predecirá valores mas altos para el gasto calórico.

-Al modificar la variable height individualmente desde un mínimo de altura de 126.0 hasta 155.0 el valor predicho disminuye, pero a partir del 156.0 en adelante la predicción del gasto calórico aumentara.

-Al modificar la variable weight individualmente se observo que al aumentarla, el gasto calórico aumenta.

-Al modificar la variable duration individualmente el gasto calórico aumenta entre mayor sea la duración.

-Al modificar la variable heart rate individualmente a mayor ritmo cardiaco, mayor gasto calórico.

-Al modificar la variable Body temp individualmente a mayor temperatura, mayor gasto calórico.

-Al modificar las variables en conjunto se obtuvo que con casi todas las variables al aumentarlas el gasto calórico aumentaba y al disminuirlas el gasto calórico disminuía, la única excepción fue el Body temp que al aumentarlo el gasto calórico disminuía y al disminuir el Body temp el gasto calórico aumentaba.


**6.**  **Investigue y explique las siguientes estrategias:**

**K-Fold Cross Validation.**

**Leave-One-Out Cross Validation (LOOCV)**

K-Fold Cross Validation:

Funciona dividiendo el dataset en k subconjuntos de igual tamaño, el modelo se entrena K veces, cada vez usando K-1 pliegues para entrenamiento y 1 pliegue para validación.


Leave-One-Out Cross Validation:

Entrena el modelo tantas veces como datos tenga el dataset, utilizando solo un dato para validación y el resto para el entrenamiento en cada iteración.


**A.** **¿Son aplicables estas estrategias al dataset elegido?**

Si se puede aplicar la estrategia K-Fold Cross Validation al dataset elegido, porque este es lo suficientemente grande como para aplicar el método.

No se puede aplicar Leave-One-Out Cross Validation porque el dataset es demasiado grande, lo que generaría un consumo muy grande de memoria.

**B.** **¿Qué beneficios tendrían frente al esquema de validación
tradicional (train/val/test)?**

El K-Fold Cross Validation hace un mejor uso de los datos porque usa todos los datos para entrenar y validar, tiene menor varianza y detecta el overfitting.


El Leave-One-Out Cross Validation usa todos los datos, tiene un bias muy bajo y como cada muestra se usa exactamente una vez para validacion tiene resultados reproducibles que no dependen de una divison aleatoria.




