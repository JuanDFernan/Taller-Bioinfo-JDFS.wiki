# Sección filogenómica
Para este análisis se realizó diferentes árboles filogenéticos a partir de datos provenientes de este [artículo ](https://doi.org/10.1093/sysbio/syw057), correspondientes a datos genómicos de tetrápodos y sus parientes cercanos. Para el análisis realizado, se hallaron regiones ortólogas con Orthofinder, se realizó un filtraje de calidad con PREQUAL, se alinearon las secuencias con MAFFT y finalmente se concatenaron con FASconCAT. 

Posteriormente se realizaron los arboles a continuación:


## Árboles de máxima verosimilitud
Con el objetivo de comparar los resultados obtenidos mediante dos metodologías diferentes, se realizaron árboles siguiendo dos análisis (partitioned y unpartitioned), estos pueden ser encontrados a continuación: 
### Árbol partitioned
Este primer árbol de máxima verosimilitud se realizó sin tener en cuenta (o sin especificarse) las divisiones por genes de las secuencias concatenadas, obteniendo el siguiente árbol:
![partitioned treefile](https://github.com/JuanDFernan/Taller-Bioinfo-JDFS/assets/104547468/34bcf9c6-a5d0-4b70-8192-383a628f4806)



### Árbol Unpartitioned

![unpartitioned treefile](https://github.com/JuanDFernan/Taller-Bioinfo-JDFS/assets/104547468/142fdad9-ddfb-4276-895b-21c9a7fabf88)


## Árbol Coalescencia 

![species_tree_ASTRAL tre](https://github.com/JuanDFernan/Taller-Bioinfo-/assets/104547468/765ede71-f161-45d5-a249-099b1231a0b3)
