## SAMBA

-Primer que tot haurem d'instal·lar samba. Ho fem amb la comanda "apt install samba".

![image](https://user-images.githubusercontent.com/101899182/167178935-4ff388b5-4792-4f89-bfaa-034c0547b180.png)

-En el fitxer de configuració de samba (/etc/samba/smb.conf) escriurem les següents linies.

![image](https://user-images.githubusercontent.com/101899182/167184020-63a81848-4afe-464f-91b0-4ac958350fa8.png)


-Ara, crearem la carpeta i dins d'ella crearem un fitxer.

![image](https://user-images.githubusercontent.com/101899182/167183685-64084f3a-da15-403b-9492-16062e634ca0.png)

-Quan entrem a la carpeta des d'un altre ordinador, veiem que no podem crear cap fitxer ni cap carpeta nova, ja que només tenim permisos de lectura.

![image](https://user-images.githubusercontent.com/101899182/167184582-1069a96e-be15-4c19-97e7-228898de03e4.png)

-Ara, farem l'accés amb un usuari públic.

![image](https://user-images.githubusercontent.com/101899182/167250405-0dd4435d-de9e-4eba-8ee2-2e623c40e12c.png)


-Crearem una carpeta per a fer la prova.

![image](https://user-images.githubusercontent.com/101899182/167186616-90d38339-8f9b-49d1-9535-c246137ed1ab.png)

-Haurem de crear un usuari públic per fer la prova. L'usuari serà public i la contrasenya 123456

![image](https://user-images.githubusercontent.com/101899182/167250306-705738ce-a7e1-4804-a0a1-4552ec0c1392.png)

![image](https://user-images.githubusercontent.com/101899182/167250605-2b176689-1ccb-4221-bd68-ad779a203886.png)


-Anirem al Windows i ens tornarem a connectar a les carpetes compartides. En aquest cas quan vulguem obrir la carpeta "usuari_public" ens demanara un usuari. Posarem l'usuari public.

![image](https://user-images.githubusercontent.com/101899182/167250581-bec6e63d-871a-4fb2-9618-37dbdfd948fc.png)

-Veiem que hem pogut entrar i editar.

![image](https://user-images.githubusercontent.com/101899182/167250591-6c05b650-7cbe-4a09-a443-e67d884ff472.png)

-Ara, farem la prova amb l'usuari roger. 

![image](https://user-images.githubusercontent.com/101899182/167251491-4494e7bd-9172-44d1-9cbf-1858a55617fb.png)

-Veiem que no m'ha deixat accedir.

![image](https://user-images.githubusercontent.com/101899182/167251900-f880ab0f-854e-4aef-b0e7-4226b3672734.png)









