Cualquier persona puede replicar el trabajo de PADeCI, de acuerdo a las necesidades de la persona interesada, es posible acceder a los datos del repositorio de las siguientes maneras: 
- Clonar el repositorio en la computadora
- Descargar los archivos de interés
- Extraer los datos de una base específica directamente desde R con un url de GitHub sin necesidad de descargar archivos, ni el respositorio.


#### Ejemplo de uso de los datos (extracción directa del url con R)
1. Seleccionar la base de interés 
El repositorio incluye numerosas bases de datos (más detalles en la sección de análisis en el apartado de descripción de las carpetas). En este caso utilizaremos la base de casos COVID-19  desagregada a nivel municipal actualizada el 4 de junio de 2020. 

2. Obtener la url para el formato raw de la base de datos 
Una vez seleccionada la base que se utilizará, es necesario abrirla en formato raw y copiar el url que aparece en el navegador. 

<p align="center">
<img src = "https://github.com/PADeCI/covid19-mx-data/blob/master/tutorial1.png" alt="logo" width="700"/>
</p> 



<p align="center">
<img src = "https://github.com/PADeCI/covid19-mx-data/blob/master/tutorial2.png" alt="logo" width="700"/>
</p> 


3. Importar base de datos directo de la url 
Se usa el siguiente comando para crear el objeto en R que contendrá la base, nótese que utiliza el url de la base tipo raw de GitHub del paso anterior. 

```r
mi_base <- read.csv("https://raw.githubusercontent.com/PADeCI/covid19-mx-data/master/data/state/covid_ssa_state_2020-06-23.csv?token=AMIIVUNFFZ5DS5ZKVCAK3SC66PWQS")
```
4. Explorar datos
Para una exploración rápida de la base se puede utilizar el comando `head()` y para ver toda la base el comando `View()`. En este ejemplo sería: 

```r
head(mi_base) 
View(mi_base) 
```
A partir de este punto la persona puede decidir qué hacer con los datos y proceder a realizar su propio análisis. 
