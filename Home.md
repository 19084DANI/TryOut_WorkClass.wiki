# Programa 01
Se realizaron las siguientes actividades
* Crear hola mundo
```
nano o vim -> Realizar una nueva hoja para codificar

public class hellloWorld{                                             
         public static void main(String[] args){                      
                 System.out.println("HOLA MUNDO");                    
        }                                                             
 }                                                                 
```
* Configuracion de Git
```
git config --global user.name "Nombre del usuario"
git config --global user.email "Correo Preferencial"
git config --global --list -> Ver el usuario y contraseña
git -M main -> Cambiar el nombre de master a main para una mejor configuración
```
```
git init -> **Iniciar repositorio**
git add . -> **Agregar todo**
git status -> **Estatus**
git status -s -> **Estatus resumido**
git commit -m "Dar una descripción a los cambios" 
git log -> **Mostrar todos los cambios Realizados**
git push -u origin main -> **Subir a nube por primera vez**
git push -> **Subir a "nube"**
git pull -> **Bajar de "nube"**

touch file{1..9}.txt -> **Crear (en este caso 9) archivos**
```
* Conectar con github
```
ssh-keygen -t ed25519 -C "Correo Preferencial" -> **genera un par de claves SSH (una privada y una pública)**
ll -a -> **Listar archivos en el directorio**
cd .ssh -> **entrar al ese directorio .shh**
eval "$(ssh-agent -s)" -> **Genera un Código personal**
ssh-add ~/.ssh/id_ed25519.pub -> **Agrega tu clave privada a ssh**
ssh -T git@github.com ->Comprueba si se puede conectar a github
```
