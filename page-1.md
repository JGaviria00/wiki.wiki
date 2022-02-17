# Virtual machine


### Requirements
- Have a gmail account on the condorlabs.io domain 
- Installing VMware Fusion
 [VMware Fusion](https://www.vmware.com/go/getfusion).
- Tener instalado y configurado [FortiClient VPN](https://filestore.fortinet.com/forticlient/downloads/FortiClientVPNOnlineInstaller_6.2.dmg) (Se necesita clave de activacion, preguntar a NULL por interno de slack).
------------
### Step 1

Download the [virtual machine](https://drive.google.com/file/d/18Uq8pqpWZDm-mU4VbB8hIhgcs8OnlmKN/view).

------------

## Step 2
Extract the .zip file and open the virtual machine in VMWare by double clicking the file **Windows 10 x64.vmwarevm**.

------------

## Step 3
Login with the password:
**ctgisfisf**

------------
## Step 4
Once using the virtual machine, you will not have internet connection since the IP is static, therefore you will have to change it to a dynamic IP with the following instructions:

- In the taskbar you’ll find this icon:

    [![Screen-Shot-2022-02-14-at-11-22-58-AM.png](https://i.postimg.cc/yY4ctG4Z/Screen-Shot-2022-02-14-at-11-22-58-AM.png)](https://postimg.cc/dD6hT40s)
    
- Right click and select **Open network and sharing center**.

    [![Screen-Shot-2022-02-14-at-11-37-16-AM.png](https://i.postimg.cc/SsLksjRq/Screen-Shot-2022-02-14-at-11-37-16-AM.png)](https://postimg.cc/34wPf82b)

- Click **change adapter settings**.

    [![Screen-Shot-2022-02-14-at-11-39-13-AM.png](https://i.postimg.cc/8crdMQ81/Screen-Shot-2022-02-14-at-11-39-13-AM.png)](https://postimg.cc/xNnbVZT7)
- Right click Ethernet 2 and select **Properties**.

    [![Screen-Shot-2022-02-14-at-11-45-41-AM.png](https://i.postimg.cc/3ws2hf4V/Screen-Shot-2022-02-14-at-11-45-41-AM.png)](https://postimg.cc/xkPXyRP3)
- Find and select IPV4 in the items list, then click **Properties**.

    [![Screen-Shot-2022-02-14-at-11-46-16-AM.png](https://i.postimg.cc/W4ghGNzY/Screen-Shot-2022-02-14-at-11-46-16-AM.png)](https://postimg.cc/8FkpDVhL)
- Check **Obtain an IP address automatically** and **Obtain DNS server address automatically**, and click OK.

    [![Screen-Shot-2022-02-14-at-11-46-57-AM.png](https://i.postimg.cc/3wKPB9xM/Screen-Shot-2022-02-14-at-11-46-57-AM.png)](https://postimg.cc/870KkRvw)
- After a few seconds a system window will appear and you’ll click **YES**.

------------
## Step 5
Now you’ll have to set up the VPN to access the database.
- In your Mac right click VMware and select **Virtual machine library**.
- Buscamos la maquina en la que estamos trabajando, click derecho y seleccionamos settings. 

    [![Screen-Shot-2022-02-14-at-12-05-21-PM.png](https://i.postimg.cc/VkR7YCjm/Screen-Shot-2022-02-14-at-12-05-21-PM.png)](https://postimg.cc/K117f4qH)
- Click *netword adaoter*

    [![Screen-Shot-2022-02-14-at-12-03-31-PM.png](https://i.postimg.cc/JznXkDf1/Screen-Shot-2022-02-14-at-12-03-31-PM.png)](https://postimg.cc/RNkqrFC8)
- Select *Share with my Mac*.

    [![Screen-Shot-2022-02-14-at-12-04-02-PM.png](https://i.postimg.cc/L4Dh34Bh/Screen-Shot-2022-02-14-at-12-04-02-PM.png)](https://postimg.cc/z3LJJrQ1)
- You can now turn on the VPN directly from your Mac. 

------------
## 6to paso
At last, you’ll have to identify yourself in git, so you will not commit anything under someone else's name.
- Open **git bach**.

    [![Screen-Shot-2022-02-16-at-9-34-53-AM.png](https://i.postimg.cc/xCMjD8db/Screen-Shot-2022-02-16-at-9-34-53-AM.png)](https://postimg.cc/MMZJ1WVW)
- Write these commands.
    ```sh
    git config --global user.email "you@example.com"
    git config --global user.name "Your Name"
    ```

------------
Una vez esta todo configurado, ya puedes trabajar en los servicios, ademas tenemos esta [wiki](https://github.com/cebroker/ceb-secure/wiki/CEB-set-up#lets-try-our-configurations) donde pasan una serie de validaciones para confirmar que todos esos servicios esten funcionando apropiadamente (como el Homepage, APIv2, launchpad, CEB secure, etc).

------------
For more reference, [here you have more info](https://cebroker.slack.com/archives/G8E6S5GP6/p1638305428253100).