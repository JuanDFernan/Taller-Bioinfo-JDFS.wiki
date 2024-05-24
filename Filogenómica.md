# Sección filogenómica
Para este análisis se realizó diferentes árboles filogenéticos a partir de datos provenientes de este [artículo ](https://doi.org/10.1093/sysbio/syw057), correspondientes a datos genómicos de tetrápodos y sus parientes cercanos. Para el análisis realizado, se hallaron regiones ortólogas con Orthofinder, se realizó un filtraje de calidad con PREQUAL, se alinearon las secuencias con MAFFT y finalmente se concatenaron con FASconCAT. 

Posteriormente se realizaron los arboles a continuación:


## Árboles de máxima verosimilitud
Con el objetivo de comparar los resultados obtenidos mediante dos metodologías diferentes, se realizaron árboles siguiendo dos análisis (partitioned y unpartitioned), estos pueden ser encontrados a continuación: 
### Árbol partitioned
Este primer árbol de máxima verosimilitud se realizó teniendo en cuenta las divisiones por genes de las secuencias concatenadas, obteniendo el siguiente árbol:
![partitioned treefile](https://github.com/JuanDFernan/Taller-Bioinfo-JDFS/assets/104547468/34bcf9c6-a5d0-4b70-8192-383a628f4806)

En este se puede observar como se presentan altos valores de bootstrap (>75%) que soportan los nodos, a excepción de un único nodo que presenta un valor de 46%, siendo un valor bajo. 
### Árbol Unpartitioned
Este  árbol de máxima verosimilitud se realizó sin tener en cuenta (o sin especificarse) las divisiones por genes de las secuencias concatenadas, obteniendo el siguiente árbol:

![unpartitioned treefile](https://github.com/JuanDFernan/Taller-Bioinfo-JDFS/assets/104547468/142fdad9-ddfb-4276-895b-21c9a7fabf88)

Al comparar los valores obtenidos con los dos métodos para árboles de máxima verosimilitud, se observa como los valores de soporte de los nodos son muy similares entre si, presentándose las misma agrupaciones en ambos, aunque con algunas variaciones en los valores de bootstrap, siendo algunas ligeramente más bajas en el árbol unpartitioned.

## Árbol Coalescencia 

![species_tree_ASTRAL tre](https://github.com/JuanDFernan/Taller-Bioinfo-/assets/104547468/765ede71-f161-45d5-a249-099b1231a0b3)

Este ultimo árbol corresponde a un árbol de coalescencia, en el cual se realiza una comparación de diferentes genes con el fin de estimar el ancestro en común más reciente de los organismos evaluados, en este se observa bootstraps en su mayoría altos (iguales o mayores a .8) a excepción de algunos entre .5 a .7. Adicionalmente, a comparación de los árboles de máxima verosimilitud, algunas diferencias en las agrupaciones resultantes se pueden observar, por ejemplo, _Homo sapiens_ y _Mus musculus_ se agrupan en ambos árboles ML, mientras que en el árbol de coalescencia _Homo Sapiens_ está agrupado con _Canis lupus_, mientras que _Mus musculus_ se agrupa con el clado que contiene a humanos y lobos, junto con _Dasypus novemcintus_ (armadillos). Por lo que las agrupaciones pueden verse alteradas dependiendo del tipo de metodología a escoger.  