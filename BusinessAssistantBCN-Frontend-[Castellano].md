# BusinessAssistantBCN Frontend

BusinessAssistantBarcelona es un asistente de negocio para emprendedores. Pretende facilitar la toma de decisiones para pequeños y medianos emprendedores y dar soporte en la realización de un estudio de mercado personalizado por el mismo usuario dentro de la ciudad de Barcelona. Además, le conecta con fuentes públicas de datos que apoyen su idea, tales como subvenciones, requerimientos, fondos disponibles y otra información que le permita canalizar su información para dibujar una perspectiva lo más amplia posible y evaluar la viabilidad de su proyecto. El usuario puede guardar toda la información que recabe en un área personal, así como descargarla en diversos formatos para su evaluación posterior.
Finalmente, en una segunda fase se necesitará asesoramiento profesional personalizado para elaborar un plan de viabilidad como emprendedor (accesible desde la página).

* [Aspectes funcionals](#aspectosfuncionales)
	- [Mapa de navegació opció 'El Meu Entorn'](#mapamientorno)
	- [Interfície d'usuari](#interfaz)

* [Aspectes tècnics](#aspectostecnicos)
	- [Jerarquía de clases 'El Meu Entorn'](#jerarquiaclases)
	- [Diagrama de flujo de Login desde acceso directo](#directlink)


## <a name="aspectosfuncionales">Aspectos funcionales</a>

El usuario puede acceder a dos opciones desde la página de inicio:
* Mi Entorno. Permite ejecutar búsquedas por gremio y zona para localizar posibles proveedores y potenciales competidores
* VirtualAssistant. Inicializa la toma de datos para proveer información relevante para el usuario. Dirige el asistente para ayudarle en la toma de decisiones previas a la elaboración de un plan de negocio. Véase la secuencia del Asistente en 
[steps_BusinessAssistant.xlsx](https://github.com/IT-Academy-BCN/BusinessAssistantBCN-frontend2/files/10507521/steps_BusinessAssistant.xlsx)


### <a name="mapamientorno">Mapa de navegación 'Mi Entorno'</a>

![MyEnvironmentDiagram](images/mapa_navegacion_miEntorno.png)


## <a name="aspectostecnicos">Aspectos técnicos</a>

El backend del aplicativo está construido con Spring Framework en un entorno containerizado con multitud de microservicios, cuya responsabilidad detallamos a continuación:

* **BusinessAssistant-login**. Contiene mecanismo de autenticación mediante JWT
* **BusinessAssistant-gencat**. Provee información necesaria para el emprendedor, basada en las API públicas de https://analisi.transparenciacatalunya.cat/
* **BusinessAssistant-opendata**. Suministra información para conocer datos del entorno de la ciudad basada en la API pública de https://opendata-ajuntament.barcelona.cat/data/es/dataset
* **BusinessAssistant-mydata**. Alberga el área privada del usuario
* **BusinessAssistant-usermanagement**. Maneja la gestión de perfiles para el acceso al aplicativo y áreas privadas 

Los endpoints disponibles de backend son los descritos en el documento
[endpoints.xlsx](https://github.com/IT-Academy-BCN/BusinessAssistantBCN-backend/files/10434243/endpoints.xlsx)

### <a name="architecture">Arquitectura</a>

![architecture](https://user-images.githubusercontent.com/1706861/223979142-bcc84e8f-ee6a-49e5-b06e-d14bd089c0da.png)


### <a name="directlink"> </a>

![MyEnvironmentDiagram](images/flowchart_login_direct_access.png)


### <a name="jerarquiaclases">Jerarquia de classes 'Mi entorno'</a>

![MyEnvironmentDiagram](images/jerarquia-clases.JPG)