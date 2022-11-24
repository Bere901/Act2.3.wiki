Para esta actividad lo primero que hay que hacer es crear una máquina virtual.

Para ello hacemos uso de la plataforma [Google Cloud](https://cloud.google.com/?utm_source=google&utm_medium=cpc&utm_campaign=latam-MX-all-es-dr-BKWS-all-all-trial-e-dr-1011454-LUAC0010195&utm_content=text-ad-none-any-DEV_c-CRE_512379899402-ADGP_Hybrid%20%7C%20BKWS%20-%20EXA%20%7C%20Txt%20~%20GCP_General-KWID_43700062784667416-kwd-301173107424&utm_term=KW_google%20cloud-ST_Google%20Cloud&gclid=CjwKCAiAyfybBhBKEiwAgtB7frLNfZuc1_b0aRw8TxprfGrjK_Y8h4tcicfW7D1e65it5lQjyQ-vfRoCSQMQAvD_BwE&gclsrc=aw.ds). 

Por ello primero se crea una cuenta.

Ojo te pedirá ingresar una tarjeta, pero tenemos un periodo de prueba, por lo que nosotros ingresamos la tarjeta pero al final del curso cancelaremos la cuenta para que no nos genere algún cobró.

 Al finalizar este proceso, la pantalla debe verse de esta manera.
![a1](https://user-images.githubusercontent.com/99983026/203861386-3e306f21-7fae-4d9b-85e8-143264bbc9f8.jpg)

Posteriormente crearemos un a computadora en la nube con google cloud, para ello primero debemos crear una instancia de Máquina Virtual, por lo que iremos a la barra lateral, daremos clic a "Compute Engine" y después damos clic en "Instancias de VM".

![a2](https://user-images.githubusercontent.com/99983026/203861558-bdb9d4ce-3624-494f-b260-807066d21ee2.jpg)


En la nueva página daremos clic a "crear instancia"
 
![a3](https://user-images.githubusercontent.com/99983026/203861646-51bf5777-9de7-483d-b088-dbe802e3c226.jpg)

Seleccionamos las características deseadas para el proyecto a realizar.
En nuestro caso utilizamos como tipo de máquina un "e2-highcpu-8 (8 CPU virtuales, 8 GB de memoria)
![a4](https://user-images.githubusercontent.com/99983026/203861791-102bfffc-7847-4f44-b929-90c26bb35534.jpg)

y como disco de arranque le agregamos el siguiente:
![a5](https://user-images.githubusercontent.com/99983026/203861870-a81373de-06d3-4042-8fed-dbe2ab4faab2.jpg)

posteriormente y con todas las configuraciones listas, creamos la instancia.

![a6](https://user-images.githubusercontent.com/99983026/203862052-3ea54868-b1f1-43a2-b63c-e6b1fc69097f.jpg)

Esto debe aparecer en la pantalla, posteriormente se da clic en la pestaña de "SSH".

![a7](https://user-images.githubusercontent.com/99983026/203862342-6ea5f4eb-5ddd-4241-9229-bd8a436b40d8.jpg)

Luego se da clic en  "Abrir en otra ventana del navegador".

![a8](https://user-images.githubusercontent.com/99983026/203862426-e5010073-ab45-4873-bd4f-d9de5a021369.jpg)

Una vez abierta la ventana de la terminal, procedemos a instalar gcc con el siguiente comando "sudo apt-get install gcc" y cuando sea el momento se pone "Y" para continuar con la instalación.

![a10](https://user-images.githubusercontent.com/99983026/203862725-62d9db75-65af-437a-80fc-88a54138ed1f.jpg)


Cada que se quiera correr un archivo hay que dar clic en "SUBIR ARCIIVO" para seleccionarlo y subirlo, de igual forma cada que se modifique el archivo se debe subir una versión.

![a12](https://user-images.githubusercontent.com/99983026/203863275-cfa66530-610a-402b-bd0b-5acc9a035e0b.jpg)

Cada archivo se corrió tanto en la máquina virtual como en la computadora física, los resultados se reflejan en el PDF nombrado como "Act2.3_A0175346"



