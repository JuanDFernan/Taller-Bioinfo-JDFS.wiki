## Metodología 

En esta sección se realizó un análisis de expresión diferencial con trancriptomas de levadura, realizando filtrado y limpiado de las lecturas, con el posterior ensamblaje de los trasncriptomas y con la comparación de la expresión. 

## Multidimensional scaling (MDS)

![](https://github.com/JuanDFernan/Taller-Bioinfo-/blob/main/MDS.jpg)

En el estudio se realizan 4 tratamientos: crecimiento logarítmico (Sp_log), fase de meseta (Sp_plat), choque térmico (Sp_hs), y crecimiento diáuxico (Sp_ds). Inicialmente se realizó un PCA para analizar la varianza explicada de las variables, explicando un 63% de esta la dim1 y un 27% la dim2. La varianza por la dim1 son muy observables entre plat y log, siendo el principal componente que explica su varianza, ya la dim2 los afecta de manera relativamente similar. log se ve afectada relativamente más que los demás tratamientos. hs se ve afectada por la dim1 y no por la dim2, mientras que lo contrario ocurre con plat. 

## Tabla con valores de comparación de la expresión
Para iniciar el análisis de expresión, se mostraron los resultados en una tabla, reflejando genes sobre o subexpresados para cada comparación (4 tratamientos = 6 comparaciones posibles):

| Tratamiento | Subexpresado   | Sobreexpresado  | No significantes |
|----------|----------|--------|-------|
|hs vs ds|        70      |        82       |        169       |
|hs vs log|        65      |        78       |        178       |
|ds vs log|        70      |        82       |        169       |  
|hs vs plat|        93      |        71       |        157       | 
|ds vs plat|        90      |        76       |        155       |      
|log vs plat|       113      |        84       |        124       |    

Se puede observar como el tratamiento que cuenta con la comparación que muestra una mayor diferenciación en perfiles de expresión es log vs plat, la cual muestra la menor cantidad de diferencias de expresión no significativas, mientras que los más similares fueron hs y log, con la mayor cantidad relativa de genes siendo expresados sin diferencias significativas.  

## Heatmap 

Posteriormente se realizó un mapa de calor, en el cual se observa la variabilidad de la expresión de cada gen a analizado para cada tratamiento, siendo posible notar los genes más y menos expresados para cada tratamiento, aparte de ver como cambia esta expresión entre estos, las regiones mas brillantes correspondes a las más expresadas, mientras que las más rojas menos. Por ejemplo, para hs, se ve una notable sobreexpresión del ensamblaje TRINITY_DN23, mientras que una baja de DN48 y DN40.

![](https://github.com/JuanDFernan/Taller-Bioinfo-/blob/main/Heatmap.jpg)

## Volcano plots
Por ultimo se realizó volcano plots para cada comparación entre tratamientos, mientras más a la izquierda o derecha  (eje x) se encuentra un punto representa si este está subexpresado o sobrexpresado (respectivamente), siendo cercanos a 0 los que no cuentan con una expresión diferencial considerable, mientras que su movimiento en el eje y refleja la significancia de esta diferencia. 
A continuación los volcano plots de todas las comparaciones a realizar.  
1. Comparación ds vs hs 

![](https://github.com/JuanDFernan/Taller-Bioinfo-/blob/main/vol_dshs.jpg)

2. Comparación ds vs log

![](https://github.com/JuanDFernan/Taller-Bioinfo-/blob/main/vol_dslog.jpg)

3. Comparación ds vs plat 

![](https://github.com/JuanDFernan/Taller-Bioinfo-/blob/main/ds_plat.jpg)

4. Comparación hs vs log

![](https://github.com/JuanDFernan/Taller-Bioinfo-/blob/main/hs_log.jpg)

5. Comparación hs vs plat 

![](https://github.com/JuanDFernan/Taller-Bioinfo-/blob/main/hs_plat.jpg)

6. Comparación log vs plat 

![](https://github.com/JuanDFernan/Taller-Bioinfo-/blob/main/log_plat.jpg)

_Fin_