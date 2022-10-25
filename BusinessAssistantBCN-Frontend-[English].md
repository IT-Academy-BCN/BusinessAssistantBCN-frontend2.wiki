# BusinessAssistantBCN Frontend

BusinessAssistantBarcelona is a business assistant for entrepreneurs. Its objective is to facilitate decision-making for small and medium-sized entrepreneurs and give support in carrying out a personalized market study by the same user within the city of Barcelona. In addition, it connects you with public data sources that support your idea, such as grants, requirements, available funds and other information that allows you to channel your information to draw the broadest possible perspective and evaluate the viability of your project. The user can save all the information collected in a personal area, as well as download it in various formats for your posterior evaluation.
Finaly, in a second fase it will need a personalized professional assesment for elaborating a plan of viability as entrepreneurs (accessible within the page).

* [Functional aspects](#aspectosfuncionales)
	- [Navigation map 'My envorinment'](#mapamientorno)
	- [User interface](#interfaz)
* [Technical aspects](#aspectostecnicos)


## <a name="aspectosfuncionales">Functional aspects</a>

The user can access to two options from the home page:
* My Environment. Allows you run searches for guilds and zones to local possible providers and potencial competitors
* VirtualAssistant. Initiates data collections to provide relevant information for the user. Directs the assistant for help you in making previous decisions to elaborate a business plan.

### <a name="mapamientorno">Navigation map 'My envorinment'</a>

![MyEnvironmentDiagram](images/mapa_navegacion_miEntorno.png)

### <a name="interfaz">User interface</a>

For better understanding of application flow, we include the Frontend flow in the article  [User interface](/IT-Academy-BCN/BusinessAssistantBCN-frontend2/wiki/Interfaz-de-Usuario)


## <a name="aspectostecnicos">Technical aspects</a>

The backend of application is built with Spring Framework in an environment containerized with multiplies microservices, whose responsibility we datail below:

* **BusinessAssistant-login**. Contains mechanisms of authentification by JWT
* **BusinessAssistant-gencat**. Provides necessary information for the emtrepreneurs, based on publics API of https://analisi.transparenciacatalunya.cat/
* **BusinessAssistant-opendata**. Supplies information to know environment data of the city based in public API of https://opendata-ajuntament.barcelona.cat/data/es/dataset
* **BusinessAssistant-mydata**. Protect the user's private area
* **BusinessAssistant-usermanagement**. Handles the management of profiles to access the application and private areas 

You can see all endpoints available at document
[endpoints.xlsx](https://github.com/IT-Academy-BCN/BusinessAssistantBCN-backend/files/9858297/endpoints.xlsx)