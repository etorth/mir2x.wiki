You can host your monoserver on **Oracle Cloud** without costing a penny.

- register for Oracle Cloud, it asks for your name/address/creditcard, but won't charge you if you select the free plan. There are tons of HOWTO if you google it.

- when you have the Oracle Cloud account, you need to create a vm instance.

  - goto compute/instances
![image](https://user-images.githubusercontent.com/1754214/167315483-8fa7eed8-7f80-4a0d-b997-2179be2550e2.png)

  - select "create instance"
![image](https://user-images.githubusercontent.com/1754214/167315467-0ffd82b2-e795-4f9b-9f37-5a2e76747fdd.png)

  - goto "Image and Shape", click "Edit"
![image](https://user-images.githubusercontent.com/1754214/167315805-c40f7339-29a3-4650-8eaf-65f5c93a6366.png)

  - goto "Change image", select Ubuntu or whatever you prefer
![image](https://user-images.githubusercontent.com/1754214/167315685-f582e08e-2e23-413b-91f8-07a87cce4deb.png)

  - goto "Add SSH keys", you can upload your own key-pair, or let it generate one for you, you need to **save the private key here** because you need it to ssh to the machine later, and this "save private key" will not be shown again
![image](https://user-images.githubusercontent.com/1754214/167315789-6e65ef45-db0c-4fc6-ae3e-7e456bda0050.png)

  - all set and click "create", the page jumps to the instance information page, it takes about 1 minutes for the machine goes into "RUNNING" mode, and you can see the public IP address you need to ssh to
![image](https://user-images.githubusercontent.com/1754214/167315924-18a3ebcd-4ecd-4c2e-a346-500589327714.png)


- now the machine is ready for you to login into, we can ssh into it, here needs the saved "private key file", I am using mobaxterm as example, it's free and convenient with the default X server, you don't need to install/configure any extra X server application like Xming.

  - in mobaXterm, select "Session"
![image](https://user-images.githubusercontent.com/1754214/167316219-681a4ddb-3cbb-4562-b4d4-a14d4e442abc.png)

  - create ssh session, and setup information as following, then click "OK"
    - Remote host: the public IP address of your vm instance
    - Specify username: "ubuntu" if you selected vm instance image as "Ubuntu", if you select other images, it's different.
    - Use private key: enable this and use the "private key file" you saved here.
![image](https://user-images.githubusercontent.com/1754214/167316479-54ac79ed-076e-48d5-a3a1-c50716277914.png)

  - now you should be able to login into the vm instance
![image](https://user-images.githubusercontent.com/1754214/167316694-ad69cd5c-7cab-4a44-90f0-4a5800b0f5ec.png)


- for many people if they only needs a linux playground they can stop here, the vm instance is a fully powered linux system. For us since we need to run monoserver on this linux and connects to it, we continue for more configuration.

- configure the vm instance subnet to allow all outside connects into this machine

  - select "Primary VNIC/subnet"
![image](https://user-images.githubusercontent.com/1754214/167316901-aa21efc5-f6ba-44bf-81d6-ceed49332fb1.png)

  - select "Default Security List"
![image](https://user-images.githubusercontent.com/1754214/167317045-a2517ee3-61bd-4c6d-b543-6e5efb221e1e.png)

  - select "Add Ingress Rules"
![image](https://user-images.githubusercontent.com/1754214/167317086-2cf17df4-0243-4e64-8cb2-b8c499be0096.png)

  - select "CIDR/0.0.0.0/0/All Protocols"
![image](https://user-images.githubusercontent.com/1754214/167317151-7534256f-0e07-44c3-88d4-ba6e736e6214.png)

  - then you should see a new rule in the "Ingress Rules" list, this is important otherwise you client can not reach monoserver running in the vm instance
![image](https://user-images.githubusercontent.com/1754214/167317187-b1645d3d-8dbe-4b3a-8d9d-ceb4037bee0e.png)

  - we also need to configure the running Linux OS inside the vm instance to open all ports, this is from: https://stackoverflow.com/a/54810101/1490269

    for what I have tested, following commands are enough to open all ports

    ```shell
    sudo iptables -P INPUT ACCEPT
    sudo iptables -P OUTPUT ACCEPT
    sudo iptables -P FORWARD ACCEPT
    sudo iptables -F
    ```

- till now the vm instance is ready to run any console command via ssh, if we run any X11 application, mobaXterm will automatically start the local X session for us as following, if local mobaXterm exits, the monoserver also exits.
![image](https://user-images.githubusercontent.com/1754214/167317544-3000ab5f-116d-4cc5-a5a8-f3f4ac1b9518.png)

- if we want everything running in remote vm instance, we need to install a headless vnc server.