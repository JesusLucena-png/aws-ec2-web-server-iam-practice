# Actividad: Mi primer servidor en EC2

**Estudiante:** Jesús David Lucena  
**Actividad:** Despliegue de servidor web en AWS EC2  
**Servicios:** EC2, IAM, S3, Security Groups

---

# 1. Evidencias de desarrollo

## Paso 12. Reglas del Security Group

Se verificaron las reglas de entrada del grupo de seguridad:

- Puerto 80 (HTTP): acceso desde cualquier dirección IPv4.
- Puerto 22 (SSH): acceso limitado a mi IP pública.

**Evidencia:**

![Evidencia paso 12](./imagenes/12.png)

---

## Paso 16. IP pública inicial de EC2

Se consultó la dirección IP pública asignada a la instancia después de su lanzamiento.

**IP pública inicial:** `3.135.230.52`

**Evidencia:**

![Evidencia paso 16](./imagenes/16.png)

---

## Paso 17. Comprobación del servidor web

Se accedió desde el navegador a la dirección pública de EC2 mediante HTTP para verificar que Apache estuviera funcionando y mostrando la página de bienvenida.

**Evidencia:**

![Evidencia paso 17](./imagenes/17.png)

---

## Paso 20. Identidad IAM de la instancia

Se ejecutó `aws sts get-caller-identity` desde la instancia EC2 para comprobar que utiliza el rol IAM asociado y no las credenciales de mi usuario administrador.

**Evidencia:**

![Evidencia paso 20](./imagenes/20.png)
---

## Paso 21. Lectura del archivo reporte.txt

Se consultó el contenido del archivo `reporte.txt` almacenado en S3 desde la instancia EC2.

La operación fue exitosa porque el rol tiene permiso para ejecutar `s3:GetObject`.

**Evidencia:**

![Evidencia paso 21](./imagenes/21.png)

---

## Paso 22. Intento de listar el bucket

Se intentó listar los objetos del bucket mediante AWS CLI.

La operación fue denegada porque el rol no tiene permiso para ejecutar `s3:ListBucket`.


**Evidencia:**

![Evidencia paso 22](./imagenes/22.png)

---

## Paso 23. Intento de listar usuarios IAM

Se intentó consultar los usuarios de IAM desde la instancia EC2.

La operación fue denegada porque el rol no tiene permisos para ejecutar `iam:ListUsers`.

**Evidencia:**

![Evidencia paso 23](./imagenes/23.png)

---

## Paso 27. Comparación de IP pública

Después de detener completamente la instancia y volver a iniciarla, se consultó nuevamente su dirección IP pública.

| Descripción | Dirección IP |
|---|---|
| IP inicial (paso 16) | `3.135.230.52` |
| IP después del reinicio (paso 27) | `77.112.252.65` |

**Resultado:** la dirección IPv4 pública automática cambió después de detener e iniciar la instancia.

**Evidencia:**

![Evidencia paso 27](./imagenes/27.png)

---

## Paso 31. Verificación de limpieza

Se verificó que no quedaran instancias EC2 en estado `running` o `stopped`.

**Evidencia:**

![Evidencia paso 31](./imagenes/31.png)

---

# 2. Script de inicialización

Archivo: `inicio.sh`

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Hola desde mi instancia EC2</h1>" > /var/www/html/index.html
```

El script automatiza la instalación y configuración de Apache durante el primer arranque de la instancia.

---

# 3. Preguntas de reflexión

### 1. ¿De dónde obtuvo la instancia las credenciales si nunca ejecuté aws configure?

La instancia obtiene las credenciales mediante el perfil de instancia asociado durante su creación. Este perfil está vinculado al rol IAM `ec2-lector-s3`.

### 2. ¿Por qué el puerto 80 puede estar abierto a todo Internet y el 22 no?

El puerto 80 se utiliza para HTTP y permite que los visitantes accedan al sitio web desde Internet.

El puerto 22 se utiliza para SSH, que permite administrar remotamente el servidor. Por seguridad, se limita a mi IP pública para reducir el riesgo de accesos no autorizados.

### 3. ¿Dónde se decidió que la instancia pudiera leer reporte.txt, pero no listar el bucket?

En la política IAM asociada al rol `ec2-lector-s3`.

Se permitió la acción `s3:GetObject` sobre el objeto específico, pero no se concedió `s3:ListBucket` sobre el bucket.


### 4. ¿Por qué cambió la IP pública al apagar y encender? ¿Qué problema traería eso en un sitio web real?

Cuando una instancia utiliza una dirección IPv4 pública automática, AWS libera esa dirección al detenerla completamente.

Al iniciarla nuevamente, AWS le asigna otra dirección pública.


### 5. EC2 es infraestructura como servicio (IaaS). ¿Qué fue responsabilidad mía y qué fue responsabilidad de AWS?

AWS proporcionó y administró la infraestructura física, el hardware, la red subyacente y los recursos necesarios para ejecutar la instancia.

Mi responsabilidad fue configurar el sistema operativo, instalar Apache, crear la página web, configurar el Security Group, administrar las claves SSH y asociar el rol IAM con los permisos necesarios.

### 6. ¿Qué habría necesitado para tener el mismo servidor en una oficina?

Habría tenido que adquirir un servidor físico con procesador, memoria RAM, almacenamiento y tarjeta de red.

---

# 4. Conclusión

Esta práctica permitió comprender cómo desplegar y administrar un servidor web utilizando Amazon EC2, integrando mecanismos de seguridad mediante Security Groups y roles IAM.

---

# 5. Lista de limpieza de recursos

- [ ] Instancia EC2 en estado `terminated`.
- [ ] Security Group eliminado.
- [ ] Par de claves eliminado de AWS.
- [ ] Archivo `.pem` eliminado del computador.
- [ ] Perfil de instancia eliminado.
- [ ] Política IAM eliminada.
- [ ] Rol IAM eliminado.
- [ ] Bucket S3 eliminado.
- [ ] Ninguna instancia en estado `running` o `stopped`.

**Nota de seguridad:** nunca incluir claves privadas, credenciales AWS ni información sensible en este documento o en repositorios públicos de GitHub.
