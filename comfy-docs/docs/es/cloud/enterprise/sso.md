---
url: https://docs.comfy.org/es/cloud/enterprise/sso/
title: Configura el inicio de sesi\u00f3n \u00fanico de empresa - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:24.412720+00:00
---

# Configura el inicio de sesión único de empresa - ComfyUI

> Source: https://docs.comfy.org/es/cloud/enterprise/sso/

## En esta página

Volver arriba

  * Preparar tu espacio de trabajo
  * Verificar tu dominio y conectar tu proveedor
  * Probar con un propietario y un miembro
  * Cambiar a SSO requerido
  * Resolver problemas de inicio de sesión



Equipos

# Configura el inicio de sesión único de empresa

Copiar páginaCopiar página

Verifica tu dominio de correo, conecta tu proveedor de identidad y prueba el acceso al espacio de trabajo antes de exigir SSO.

Copiar páginaCopiar página

El inicio de sesión único solo está disponible en los planes Empresa.

## ¿Tu equipo necesita inicio de sesión único?

Habla con el equipo de Empresa de Comfy sobre un plan Empresa con inicio de sesión único para el dominio de tu empresa.

Contactar con el equipo de Empresa

El inicio de sesión único (SSO) permite que los empleados inicien sesión en Comfy Cloud con su cuenta de empresa y lleguen directamente a tu espacio de trabajo de Empresa. Tu administrador de TI configura el proveedor de identidad y el DNS. El equipo de cuentas de Comfy conecta el dominio verificado con el espacio de trabajo y coordina el despliegue contigo.

## Preparar tu espacio de trabajo

Envía los siguientes detalles a la persona de contacto de tu cuenta de Comfy:

  * El nombre de tu espacio de trabajo contratado y la dirección de correo electrónico de un propietario del espacio de trabajo en el dominio de tu empresa.
  * Los dominios de correo electrónico que quieres conectar, tu proveedor de identidad (como Microsoft Entra ID, Okta o Google Workspace) y la persona que puede configurarlo. Identifica quién puede publicar registros DNS si otra persona gestiona el DNS.
  * El grupo de tu proveedor de identidad cuyos miembros deben ser propietarios del espacio de trabajo. Ten a mano el ID del grupo.
  * Cualquier inicio de sesión compartido en esos dominios y los scripts, las claves de API o los servicios que dependen de ellos. Incluye la cantidad prevista de usuarios para que Comfy pueda comprobar la capacidad de asientos.



## Verificar tu dominio y conectar tu proveedor

  1. Abre la invitación de configuración que WorkOS, el proveedor de SSO de Comfy, envía por correo a tu contacto de TI. Si llegó a la persona equivocada, pide a tu contacto de Comfy una nueva invitación.
  2. En el paso de verificación del dominio, copia el nombre y el valor del registro TXT que aparecen en el portal. Agrega ese registro TXT al DNS de tu dominio, vuelve al portal y selecciona **Verify**. Deja el registro en su lugar. Repite el proceso con cada dominio que conectes.
  3. Sigue las instrucciones del portal para tu proveedor de identidad. Asigna la aplicación de Comfy a las personas que probarán el inicio de sesión.
  4. Configura tu proveedor para que envíe un claim de grupo. En la configuración de WorkOS, asigna el ID de grupo de los propietarios de tu espacio de trabajo a **Admin**. En Comfy, este rol aparece como **Owner**. Los demás usuarios asignados se unen como miembros.
  5. Ejecuta la prueba de inicio de sesión del portal. Indica a tu contacto de Comfy qué dominio verificaste y si la prueba salió bien, para que puedan habilitar el lanzamiento gradual en el espacio de trabajo acordado.



Si tu licencia de Entra solo permite asignar personas de forma individual, asigna los usuarios de prueba a la aplicación y configura un claim de **Security groups** con **Group ID** como fuente.

## Probar con un propietario y un miembro

Durante el lanzamiento gradual, los empleados pueden probar el inicio de sesión de la empresa mientras sus métodos de inicio de sesión actuales siguen funcionando. Una vez que Comfy confirme que el lanzamiento gradual está habilitado, prueba con una cuenta de tu grupo de administración asignado y con otra que esté fuera de él.

  1. En un navegador, abre Comfy Cloud y selecciona **Continuar con SSO**. Ingresa el correo electrónico de trabajo del usuario de prueba y finaliza el inicio de sesión en el proveedor de identidad.
  2. Abre el menú de perfil. Confirma que esté seleccionado el espacio de trabajo de empresa esperado. Verifica que el usuario del grupo de administración aparezca como **Propietario** y que el otro usuario aparezca como **Miembro**.
  3. Si ambos usuarios aparecen como miembros, vuelve a comprobar el ID del grupo y la asignación de roles con tu contacto de Comfy. Después de corregir la asignación, cierra sesión y vuelve a iniciarla para probar de nuevo.



![El espacio de trabajo de empresa en el menú de perfil de Comfy, que muestra Propietario a la izquierda y Miembro a la derecha.](https://mintcdn.com/dripart/XQS_FOJ8m-AffFhP/images/cloud/enterprise/profile-menu-roles.png?fit=max&auto=format&n=XQS_FOJ8m-AffFhP&q=85&s=1d07d0b10bd188a24b7ff3ec5ff06e9a)

El nombre del espacio de trabajo aparece encima del plan y del rol. Estos dos ejemplos del diseño de Comfy muestran los roles que debes comprobar después de un inicio de sesión de prueba.

## Cambiar a SSO requerido

Acuerda con tu contacto de Comfy una fecha de migración. Antes de esa fecha, confirma que tus usuarios de prueba tengan los roles correctos y trabaja con Comfy para mover o resolver de otra forma los inicios de sesión compartidos y sus servicios dependientes. Informa a los empleados cuándo deben esperar el cambio. Cuando Comfy cambia tu dominio verificado a SSO requerido, los empleados de ese dominio cierran sesión una vez. Su siguiente inicio de sesión pasa por tu proveedor de identidad. Si el proveedor no está disponible, no podrán iniciar sesión en Comfy hasta que se restablezca el acceso. Si la migración bloquea el acceso de forma inesperada, contacta a tu equipo de cuentas de Comfy para coordinar un regreso al soft launch.

## Resolver problemas de inicio de sesión

  * **El portal sigue mostrando un dominio sin verificar.** Comprueba que el registro TXT en el DNS coincida con el nombre y el valor que el portal proporcionó para ese dominio exacto. Vuelve al portal y verifica de nuevo.
  * **Un usuario ve un mensaje sobre el límite de puestos.** Pide al propietario de tu espacio de trabajo que revise los puestos disponibles y las invitaciones pendientes, y luego contacta con Comfy si necesitas más capacidad.
  * **Un usuario de SSO no puede aceptar un enlace de invitación al espacio de trabajo.** Pide al administrador de tu espacio de trabajo que añada a la persona directamente.
  * **Un empleado necesita iniciar sesión desde Desktop.** Usa Comfy Cloud en el navegador para SSO. Consulta la [guía de inicio de sesión para empleados](https://docs.comfy.org/es/account/login#acceder-con-inicio-de-sesi%C3%B3n-%C3%BAnico-sso) para ver la compatibilidad actual de los clientes.



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/cloud/enterprise/sso.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/cloud/enterprise/sso)

[Descripción general](https://docs.comfy.org/es/cloud/enterprise/overview)[Presupuestos y alertas](https://docs.comfy.org/es/cloud/enterprise/budgets)
