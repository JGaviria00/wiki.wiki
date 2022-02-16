# Maquina virtual


### Requisitos
- Tener una cuenta gmail condorlabs.io.
- Tener instalado y listo [VMware Fusion](https://www.vmware.com/go/getfusion).

https://cebroker.slack.com/archives/G8E6S5GP6/p1638305428253100

### 1er paso 
Descargar la [maquina virtual](https://drive.google.com/file/d/18Uq8pqpWZDm-mU4VbB8hIhgcs8OnlmKN/view)

## 2do paso
Extraer el .zip, para posteriormente abrir la maquina virtual en el VMware dando doble click en el archivo **Windows 10 x64.vmwarevm**

## 3er paso
Ingresar la constraseña que es 
**ctgisfisf**

## 4to paso 
Una vez dentro de la maquina virtual, no tendra internet, ya que la ip esta estatica, asi que la debemos cambiar a ip dinamica de la siguiente manera: 

- En la barra de tareas buscamos el icono de internet: 

    [![Screen-Shot-2022-02-14-at-11-22-58-AM.png](https://i.postimg.cc/yY4ctG4Z/Screen-Shot-2022-02-14-at-11-22-58-AM.png)](https://postimg.cc/dD6hT40s)
    
- Luego le damos click derecho y seleccionamos Open network and Sharing center.

    [![Screen-Shot-2022-02-14-at-11-37-16-AM.png](https://i.postimg.cc/SsLksjRq/Screen-Shot-2022-02-14-at-11-37-16-AM.png)](https://postimg.cc/34wPf82b)

- Luego a Change adapter settings.

    [![Screen-Shot-2022-02-14-at-11-39-13-AM.png](https://i.postimg.cc/8crdMQ81/Screen-Shot-2022-02-14-at-11-39-13-AM.png)](https://postimg.cc/xNnbVZT7)
- Luego buscamos el ethernet 2, click derecho y properties.

    [![Screen-Shot-2022-02-14-at-11-45-41-AM.png](https://i.postimg.cc/3ws2hf4V/Screen-Shot-2022-02-14-at-11-45-41-AM.png)](https://postimg.cc/xkPXyRP3)
- Buscamos el IPV4, lo seleccionamos y le damos en properties.

    [![Screen-Shot-2022-02-14-at-11-46-16-AM.png](https://i.postimg.cc/W4ghGNzY/Screen-Shot-2022-02-14-at-11-46-16-AM.png)](https://postimg.cc/8FkpDVhL)
- Seleccionamos *obtain an IP addres automatically* y tambien seleccionamos *obtain DNS server address automatically*.

    [![Screen-Shot-2022-02-14-at-11-46-57-AM.png](https://i.postimg.cc/3wKPB9xM/Screen-Shot-2022-02-14-at-11-46-57-AM.png)](https://postimg.cc/870KkRvw)
- Despues de unos segundos nos aparecera una venta de windows en la parte derecha, debemos dar *YES*

## 5to paso
Ahora debemos configurar la VPN para acceder a la base de datos. 
- En nuestra mac seleccionamos el icono de VMware y le damos click derecho y seleccionamos *Virtual machine library*.
- Buscamos la maquina en la que estamos trabajando, click derecho y seleccionamos settings. 

    [![Screen-Shot-2022-02-14-at-12-05-21-PM.png](https://i.postimg.cc/VkR7YCjm/Screen-Shot-2022-02-14-at-12-05-21-PM.png)](https://postimg.cc/K117f4qH)
- Seleccionamos *netword adaoter*

    [![Screen-Shot-2022-02-14-at-12-03-31-PM.png](https://i.postimg.cc/JznXkDf1/Screen-Shot-2022-02-14-at-12-03-31-PM.png)](https://postimg.cc/RNkqrFC8)
- Y seleccionamos *Share with my Mac*.

    [![Screen-Shot-2022-02-14-at-12-04-02-PM.png](https://i.postimg.cc/L4Dh34Bh/Screen-Shot-2022-02-14-at-12-04-02-PM.png)](https://postimg.cc/z3LJJrQ1)
- Ya hecho esto podemos encender la VPN directamente desde nuestra mac. 

## 6to paso
Por ultimo debemos cambiar la identidad del git por la nuestra, para no hacer commits a nombre de otra persona. 
- Abrimos el **git bach**.

    [![Screen-Shot-2022-02-16-at-9-34-53-AM.png](https://i.postimg.cc/xCMjD8db/Screen-Shot-2022-02-16-at-9-34-53-AM.png)](https://postimg.cc/MMZJ1WVW)
- Y escribimos los siguientes comandos. 
    ```sh
    git config --global user.email "you@example.com"
    git config --global user.name "Your Name"
    ```