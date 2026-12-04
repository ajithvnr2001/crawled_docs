---
url: https://docs.comfy.org/es/cloud/api-keys-and-secrets/
title: Claves API y secretos de Comfy Cloud: claves de proveedor con BYOK - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:58.474753+00:00
---

# Claves API y secretos de Comfy Cloud: claves de proveedor con BYOK - ComfyUI

> Source: https://docs.comfy.org/es/cloud/api-keys-and-secrets/

## En esta página

Volver arriba

  * Descripción general
  * Abrir el panel de Credenciales
  * Agregar un secreto
  * Administrar credenciales
  * Claves de proveedor BYOK
  * Credenciales para modelos privados
  * Preguntas frecuentes



Exclusivas de Cloud

# Claves API y secretos de Comfy Cloud: claves de proveedor con BYOK

Copiar páginaCopiar página

Agrega y administra claves API de proveedores en Comfy Cloud: Runway y Google Gemini (BYOK) para nodos asociados y tokens para modelos privados.

Copiar páginaCopiar página

Esta es una función de **Comfy Cloud** y solo está disponible en la Versión de la Nube. Para aprender más acerca de Comfy Cloud, consulta [Comfy Cloud](https://docs.comfy.org/es/get_started/cloud).

## Descripción general

**Claves API y Secretos** es el panel de configuraciones de Comfy Cloud donde almacenas las claves API de proveedores que Comfy Cloud usa en tu nombre. Los valores secretos se cifran al guardarlos y el valor en sí nunca se vuelve a mostrar. El panel contiene dos tipos de credenciales:

  * **Credenciales de proveedores de modelos** : un token de Hugging Face o Civitai, que se usa para descargar modelos privados y restringidos durante la importación. Consulta [Importar modelos](https://docs.comfy.org/es/cloud/import-models) para ver el flujo de importación completo.
  * **Claves de proveedores BYOK** : una clave de Runway o Google Gemini, para que las llamadas a nodos de socios se ejecuten en tu propia cuenta de proveedor. Consulta Claves de proveedores BYOK.



## Abrir el panel de Credenciales

  1. Inicia sesión en [Comfy Cloud](https://cloud.comfy.org).
  2. Abre el diálogo de configuraciones con `Ctrl + ,` (en macOS `Cmd + ,`), o haz clic en **Settings** en el menú de Comfy Cloud.
  3. Selecciona **Secrets** en la barra lateral de configuraciones.

El panel aparece para las cuentas con sesión iniciada cuando las credenciales están habilitadas. ![La sección Secrets del diálogo de configuraciones de Comfy Cloud](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/setting_secerts-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=15ea8a8aeeb50da9bedc00429c9c05b1) La lista muestra cada credencial almacenada con su nombre, proveedor, fecha de creación y la fecha en que se usó por última vez, cuando esa información está disponible.

## Agregar un secreto

1

Iniciar un secreto nuevo

Haz clic en **Add Secret**.

2

Elegir el proveedor

Selecciona el proveedor en el menú desplegable **Provider**. La lista se carga desde Comfy Cloud, así que los proveedores agregados más adelante aparecen aquí automáticamente. Al seleccionar un proveedor se muestra su propia orientación, por ejemplo, dónde encontrar tu clave API de Runway o cómo generar una clave de Google Gemini en Google AI Studio.

3

Elegir el tipo de credencial

Los proveedores que aceptan más de un tipo de credencial muestran un selector **Credential Type**. La mayoría de los proveedores toman una sola clave API como texto. Algunos toman una credencial JSON en su lugar: pega el JSON o sube el archivo, que debe ser un objeto JSON de hasta 1 MB.

4

Nombrar el secreto

Escribe el nombre que quieras, de hasta 255 caracteres. Los nombres deben ser únicos y cada proveedor puede tener un solo secreto.

5

Ingresar el valor

Pega la clave o la credencial. El valor se cifra al guardar y no se puede volver a ver, así que conserva tu propia copia.

6

Guardar

Haz clic en **Save**. Comfy Cloud puede usar la credencial de inmediato.

![El diálogo Add Secret con los campos de nombre, proveedor y valor secreto](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/setting_secerts-2.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=b87a3c87203a4e3929ae41295281a823)

## Administrar credenciales

  * **Editar** : haz clic en el icono de edición de una credencial para renombrarla o reemplazar su valor. Si dejas el valor en blanco, se conserva el actual, y ni el proveedor ni el tipo de credencial se pueden cambiar después de crear la credencial. Para mover una credencial a otro proveedor, elimina la credencial y agrega una nueva.
  * **Eliminar** : haz clic en el icono de eliminar y confirma. Eliminar una credencial es permanente y no se puede deshacer.



## Claves de proveedor BYOK

Bring your own key (BYOK) ejecuta los nodos asociados con tu propia cuenta de proveedor en lugar de con créditos de Comfy.

  * Para los nodos asociados en Comfy Cloud, Comfy admite BYOK hoy para **Runway** y **Google Gemini**. Se pueden agregar otros proveedores a pedido para clientes de Empresa.
  * BYOK se activa por espacio de trabajo, y las llamadas a nodos asociados que se ejecutan con tu propia clave las factura ese proveedor directamente en lugar de descontar tus créditos de Comfy.
  * Para habilitar BYOK en un espacio de trabajo, [envía una solicitud de Empresa](https://www.comfy.org/contact).

Una vez que BYOK está habilitado en un espacio de trabajo, agrega la clave API del proveedor en el panel Credenciales. A partir de entonces, las llamadas a nodos asociados de ese proveedor en el espacio de trabajo se ejecutan con tu clave.

## Credenciales para modelos privados

Un token de Hugging Face o Civitai guardado en Credenciales se usa automáticamente cuando importas un modelo, y así es como se descargan los repositorios privados y restringidos. El token necesita acceso de lectura al repositorio desde el que importas, y solo se pueden importar archivos `.safetensors`. El flujo paso a paso, las carpetas de modelos compatibles y los límites de importación están en [Importar modelos](https://docs.comfy.org/es/cloud/import-models).

El panel Credenciales almacena las credenciales de proveedores externos. Es independiente de tu clave API de Comfy, que autentica las llamadas a la API de Comfy Cloud. Consulta [Obtener una clave API](https://docs.comfy.org/es/development/api-development/getting-an-api-key).

## Preguntas frecuentes

¿Usar mi propia clave sigue consumiendo créditos de Comfy?

No. Las llamadas de Nodos asociados que se ejecutan con tu propia clave BYOK las factura ese proveedor directamente, así que no consumen tus créditos de Comfy.

¿Qué proveedores puedo usar con BYOK?

Para los Nodos asociados en Comfy Cloud: Runway y Google Gemini Hoy. Otros proveedores se pueden añadir a pedido para clientes Empresa a través del [formulario de solicitud Enterprise](https://www.comfy.org/contact).

¿Cómo activo BYOK en mi espacio de trabajo?

BYOK se habilita por espacio de trabajo. [Envía una solicitud Enterprise](https://www.comfy.org/contact) y la configuraremos; después, agrega la clave de tu proveedor en el panel Secrets.

¿Puedo leer el Valor secreto después de guardarlo?

No. Las Credenciales están cifradas y el valor almacenado nunca se devuelve a la interfaz, así que guarda tu propia Copiar de la clave. Puedes reemplazar el valor en cualquier momento con **Edit** , o Eliminar el secreto y agregar uno nuevo.

¿Por qué no puedo agregar una segunda clave para el mismo proveedor?

Cada proveedor tiene un solo secreto. Agrega la nueva clave editando el secreto existente de ese proveedor, o Eliminar primero si quieres una entrada separada.

¿Por qué mi credencial no se Guardando?

Las causas comunes son un nombre Faltante, un nombre de más de 255 caracteres, un nombre que ya está en uso o un proveedor que ya tiene un secreto. Para una credencial JSON, el contenido debe analizarse como un Objeto JSON y no superar 1 MB.

Mi token está guardado, pero la Importar del modelo privado sigue fallando. ¿Ahora qué?

Verifica que el token tenga acceso de lectura al repositorio exacto desde el que estás importando. Un token sin acceso a un repositorio privado o restringido no puede Descargar.

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/cloud/api-keys-and-secrets.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/cloud/api-keys-and-secrets)

[Espacios de trabajo](https://docs.comfy.org/es/cloud/workspace)[Compartir flujos de trabajo](https://docs.comfy.org/es/cloud/share-workflow)
