**Docente: David Hormigo**

El alumnado deberá tener en cuenta los siguientes apartados: 

## Requisitos Mínimos

* El despliegue se debe realizar de manera obligatoria en AWS.
  1. Se deberá realizar en al menos una instancia **EC2**, **EKS** o **ECS**.
  2. **No se puede** utilizar Beanstalk.

* Se deberá configurar **un único servidor web o de aplicaciones** con todo los recursos integrados (lenguaje de programación, BBDD, servidor web). 
  1. Debe tener una **IP elástica asignada** y ser accesible mediante **SSH**. 
  2. Deberá Además debe funcionar en **HTTPS**.

* Adicionalmente se podrá hacer uso de:
  1. **RDS**.
  2. Servidor de base de datos dedicado.
  3. Balanceadores de carga.
  4. CDN y/o despliegue mediante uso de Github actions/Jenkins.