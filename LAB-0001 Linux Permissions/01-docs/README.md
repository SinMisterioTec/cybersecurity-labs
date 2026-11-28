# LAB-0001 — Linux Permissions

## **Objetivo**

Quiero saber cómo asignar, modificar y quitar permisos en Linux, para qué sirven, qué relación tienen con los usuarios y demostrarlo con un ejemplo en una máquina virtual.

## **¿Qué es?**

Los permisos definen lo que los usuarios o grupos pueden hacer sobre archivos o carpetas, como leer, escribir o ejecutar.

## **¿Para qué sirve?**

Sirve para proteger los archivos y carpetas, evitando que terceros puedan acceder a ellos, modificarlos o eliminarlos sin autorización.

## **Entorno**

- **Sistema operativo utilizado:** Kali Linux.
    
- **Otros sistemas compatibles:** Ubuntu y Linux Mint.
    
- **Entorno de ejecución:** máquina virtual.
    
- **Interfaz:** terminal de Linux.
    

## **Requisitos**

- Un virtualizador de máquinas virtuales.
    
- Una máquina virtual con Linux.
    
- Acceso de administrador mediante `sudo` para crear usuarios y cambiar permisos.
    

## **Paso a paso**

### **1. Creación del grupo**

Creé el grupo `lab-security` con:

```
sudo groupadd lab-security
```

### **2. Creación de los usuarios**

Creé el usuario `lab_ana`.

```
sudo useradd -m -s /bin/bash lab_ana
```

Creé el usuario `lab_carlos`.

```
sudo useradd -m -s /bin/bash lab_carlos
```

### **3. Asignación de usuarios al grupo**

Agregué al usuario `lab_ana` al grupo `lab-security`.

```
sudo usermod -aG lab-security lab_ana
```

Agregué al usuario `lab_carlos` al grupo `lab-security`.

```
sudo usermod -aG lab-security lab_carlos
```

### **4. Creación del directorio**

Creé el directorio `/opt/lab-permissions`.

```
sudo mkdir -p /opt/lab-permissions
```

### **5. Creación del archivo**

Creé el archivo `nota.txt`.

```
sudo touch /opt/lab-permissions/nota.txt
```

### **6. Asignación del propietario y grupo**

Al archivo le asigné un usuario propietario y un grupo propietario.

```
sudo chown lab_ana:lab-security /opt/lab-permissions/nota.txt
```

### **7. Asignación de permisos**

Asigné los permisos al archivo según el propietario, el grupo y otros usuarios.

```
sudo chmod 640 /opt/lab-permissions/nota.txt
```

|Categoría|Permisos|Valor|
|---|---|---|
|Propietario|`rw-`|6|
|Grupo|`r--`|4|
|Otros|`---`|0|

Representación de los permisos 640

**Propietario**

lab_ana

r

w

-

**Grupo**

lab-security

r

-

-

**Otros**

Otros usuarios

-

-

-

r = lectura · w = escritura · x = ejecución

### **8. Escritura en el archivo**

Realicé una prueba de escritura sobre el archivo `nota.txt`, ejecutando el comando en nombre del usuario `lab_ana`.

```
sudo -u lab_ana sh -c 'echo "Ana escribió" >> /opt/lab-permissions/nota.txt'
```

## **Validación**

### **1. Validación de la creación del grupo**

Comprobé que se creó el grupo con:

```
getent group lab-security
```

**Resultado obtenido:**

```
lab-security:x:1001:
```

### **2. Validación de la creación del usuario Ana**

Comprobé que se creó el usuario con:

```
id lab_ana
```

**Resultado obtenido:**

```
uid=1001(lab_ana) gid=1002(lab_ana) groups=1002(lab_ana)
```

### **3. Validación de la creación del usuario Carlos**

Comprobé que se creó el usuario con:

```
id lab_carlos
```

**Resultado obtenido:**

```
uid=1002(lab_carlos) gid=1003(lab_carlos) groups=1003(lab_carlos)
```

### **4. Validación de la asignación de Ana al grupo**

Comprobé que el usuario `lab_ana` se agregó al grupo `lab-security`.

```
id lab_ana
```

**Resultado obtenido:**

```
uid=1001(lab_ana) gid=1002(lab_ana) groups=1002(lab_ana),1001(lab-security)
```

### **5. Validación de la asignación de Carlos al grupo**

Comprobé que el usuario `lab_carlos` se agregó al grupo `lab-security`.

```
id lab_carlos
```

**Resultado obtenido:**

```
uid=1002(lab_carlos) gid=1003(lab_carlos) groups=1003(lab_carlos),1001(lab-security)
```

### **6. Validación de la creación del directorio**

Comprobé la creación del directorio con:

```
ls -ld /opt/lab-permissions
```

**Resultado obtenido:**

```
drwxr-xr-x 2 root root 4096 Nov 25 22:54 /opt/lab-permissions
```

### **7. Validación de la creación del archivo**

Comprobé la creación del archivo con:

```
ls -l /opt/lab-permissions
```

**Resultado obtenido:**

```
total 0
-rw-r--r-- 1 root root 0 Nov 25 23:02 nota.txt
```

### **8. Validación del propietario y grupo**

Comprobé que al archivo se le asignó un usuario propietario y un grupo propietario.

```
ls -l /opt/lab-permissions/nota.txt
```

**Resultado obtenido:**

```
-rw-r--r-- 1 lab_ana lab-security 0 Nov 25 23:02 /opt/lab-permissions/nota.txt
```

### **9. Validación de los permisos**

Comprobé los permisos de los usuarios sobre el archivo.

```
ls -l /opt/lab-permissions/nota.txt
```

**Resultado obtenido:**

```
-rw-r----- 1 lab_ana lab-security 0 Nov 25 23:02 /opt/lab-permissions/nota.txt
```

### **10. Prueba de lectura con Carlos**

Realicé una prueba de lectura sobre el archivo `nota.txt`, ejecutando el comando en nombre del usuario `lab_carlos`.

```
sudo -u lab_carlos cat /opt/lab-permissions/nota.txt
```

**Resultado obtenido:**

No se mostró nada porque el archivo estaba vacío, pero el comando se ejecutó correctamente. En caso de tener contenido escrito, se habría mostrado.

### **11. Prueba de acceso denegado con Carlos**

Realicé una prueba de modificación sobre el archivo `nota.txt`, ejecutando el comando en nombre del usuario `lab_carlos`.

```
sudo -u lab_carlos touch /opt/lab-permissions/nota.txt
```

**Resultado obtenido:**

```
touch: cannot touch '/opt/lab-permissions/nota.txt': Permission denied
```

Carlos no pudo actualizar las marcas de tiempo del archivo porque no tenía permiso de escritura ni era su propietario.

### **12. Validación de la escritura con Ana**

Comprobé el resultado de lo escrito por el usuario `lab_ana`.

```
sudo -u lab_ana cat /opt/lab-permissions/nota.txt
```

**Resultado obtenido:**

```
Ana escribió
```

## **Demostración**

Comprobé con capturas que Carlos podía leer, pero no escribir en `nota.txt`. Apareció un mensaje de permiso denegado al intentar modificar sus marcas de tiempo, mientras que Ana sí pudo escribir y, al leer el archivo, apareció el mensaje «Ana escribió», según los permisos asignados.

### **Resultados de las pruebas**

| Prueba                                        | Resultado |
| --------------------------------------------- | --------- |
| Carlos intenta leer                           | Permitido |
| Carlos intenta modificar las marcas de tiempo | Denegado  |
| Ana intenta escribir                          | Permitido |
| Ana intenta leer                              | Permitido |
| Kali intenta leer sin elevar privilegios      | Denegado  |

### **Evidencia 01 — Acceso denegado a Carlos**

![Acceso denegado a Carlos](../03-evidence/01-carlos-permiso-denegado.png)
### **Evidencia 02 — Escritura y lectura exitosa con Ana**

![Escritura exitosa con Ana](../03-evidence/02-ana-escritura-exitosa.png)

![Lectura exitosa con Ana](../03-evidence/02-ana-lectura-exitosa.png)
## **Restauración del entorno**

Borrar lo que creé para no dejar usuarios, grupos ni archivos de prueba en el sistema.

### **1. Eliminar el archivo**

```
sudo rm /opt/lab-permissions/nota.txt
```

### **2. Eliminar el directorio**

```
sudo rmdir /opt/lab-permissions
```

### **3. Eliminar los usuarios**

El parámetro `-r` permite eliminar también sus directorios personales.

```
sudo userdel -r lab_ana
sudo userdel -r lab_carlos
```

### **4. Eliminar el grupo**

```
sudo groupdel lab-security
```

### **5. Validar la restauración**

**Verificar la eliminación de los usuarios:**

```
id lab_ana
id lab_carlos
```

Resultado esperado: `no such user`.

**Verificar la eliminación del grupo:**

```
getent group lab-security
```

Resultado esperado: ninguna salida.

**Verificar la eliminación del directorio:**

```
ls -ld /opt/lab-permissions
```

Resultado esperado: `No such file or directory`.

