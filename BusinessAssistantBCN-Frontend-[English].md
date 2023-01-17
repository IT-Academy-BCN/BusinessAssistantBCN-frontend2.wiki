# BusinessAssistantBCN Frontend

BusinessAssistantBarcelona is a business assistant for entrepreneurs. Its objective is to facilitate decision-making for small and medium-sized entrepreneurs and give support in carrying out a personalized market study by the same user within the city of Barcelona. In addition, it connects you with public data sources that support your idea, such as grants, requirements, available funds and other information that allows you to channel your information to draw the broadest possible perspective and evaluate the viability of your project. The user can save all the information collected in a personal area, as well as download it in various formats for a later evaluation.
Finally, in a second phase a personalized professional assesment will be provided to help facilitate a plan of viability as an entrepreneur (accessible within the page).

* [Functional aspects](#aspectosfuncionales)
	- [Class hierarchy 'My envorinment'](#jerarquiaclases)
	- [Navigation map 'My envorinment'](#mapamientorno)
	- [User interface](#interfaz)
* [Technical aspects](#aspectostecnicos)


## <a name="aspectosfuncionales">Functional aspects</a>

The user can access two options from the home page:
* My Environment. Allows you to complete searches by activities and zones to locate possible business providers and potential competitors
* VirtualAssistant. Initiates data collections to provide relevant information for the user. The user directs and uses the assistant to help make decisions prior to the development of a business plan.

### <a name="jerarquiaclases">Class hierarchy 'My envorinment'</a>

![MyEnvironmentDiagram](images/jerarquia-clases.JPG)

### <a name="mapamientorno">Navigation map 'My envorinment'</a>

![MyEnvironmentDiagram](images/mapa_navegacion_miEntorno.png)

### <a name="interfaz">User interface</a>

For a better understanding of application flow, we include the Frontend flow in the article  [User interface](/IT-Academy-BCN/BusinessAssistantBCN-frontend2/wiki/Interfaz-de-Usuario)


## <a name="aspectostecnicos">Technical aspects</a>

The backend of the application is built with Spring Framework in an environment containerized with multiple microservices, whose responsibility we detail below:

* **BusinessAssistant-login**. Contains mechanisms for JWT authentification
* **BusinessAssistant-gencat**. Provides necessary information for entrepreneurs based on public APIs of https://analisi.transparenciacatalunya.cat/
* **BusinessAssistant-opendata**. Supplies environment data information of the city based on public APIs of https://opendata-ajuntament.barcelona.cat/data/es/dataset
* **BusinessAssistant-mydata**. Protect the user's private area
* **BusinessAssistant-usermanagement**. Handles the management of profiles to grant users access to the application and private areas 

You can see all endpoints available at document
[endpoints.xlsx](https://github.com/IT-Academy-BCN/BusinessAssistantBCN-backend/files/10434139/endpoints.xlsx)