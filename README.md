
<h1 style="font-size: 3em; color: #FF0000;">•  PROYECTOS EN R </h1> 

En este repositorio hay diferentes software en el lenguaje de programacion R organizados de un nivel de dificultad bajo a un nivel de dificultad alto.
Los pasos para poner en ejecución son los siguientes. Lo primero es descargar todo lo relacionado con R y el git con los datos.
Ir a la pagina web de R y descargarlo para tu sistema operativo, escoger la opción "add path" con el fin de poder ejecutar comandos de R en la terminal de comandos y usando R studio para ver cada aplicacion en ejecucion, se realizan los siguientes pasos que se muestran a continuacion.

Pagina web
```Pagina web
https://posit.co/download/rstudio-desktop/
https://cran.r-project.org/
```


El comando de consola para intalar GIT en cada sistema operativo es el siguiente, cada comando es para cada sistema operativo en ese orden, como aparece a continuacion.

WINDOWS
```Windows
winget install --id Git.Git -e --source winget
```

LINUX, Fedora, Arch Linux, CentOS
```Linux Fedora, Arch Linux, CentOS
sudo dnf install git -y
sudo pacman -S git
sudo yum install git -y
```
MAC
```MAC
brew install git
```


Luego de tener instalado R podemos ejecutar los siguientes comandos hasta llegar a la carpeta del proyecto y estando ahí abrimos en RStudio y luego descargamos el proyecto dando click en el boton verde de la pagina de git y luego la opcion dowload, otra forma de descargar los archivo es con los siguiente comandos, funciona igual en todos los sistemas operativos, primero se descargar los archivos con git.

```Terminal de comandos
git --version
git init
git clone https://github.com/guevaraStian/Proyectos_R.git
Cd Proyectos_R
git push origin master
```
El proyecto se ejecuta en Rstudio que es la IDE de R, primero se abre este IDE y luego se abre la carpeta descargada para poder ejecutar cada proyecto.
Luego que el proyecto ya se este ejecutando se darán diferentes respuestas en consola o pestañas emergentes dependiendo como este programado el software


