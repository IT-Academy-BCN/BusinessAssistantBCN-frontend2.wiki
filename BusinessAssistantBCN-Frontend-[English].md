BusinessAssistantBarcelona is a business assistant for entrepreneurs. It aims to facilitate decision-making for small and medium-sized entrepreneurs and provide support in carrying out a personalized market study by the same user within the city of Barcelona. In addition, it connects you with public sources of data that support your idea, such as grants, requirements, available funds and other information that allows you to channel your information to draw the broadest possible perspective and evaluate the viability of your project. The user can save all the information collected in a personal area, as well as download it in various formats for later evaluation.
Finally, in a second phase, personalized professional advice will be needed to prepare a viability plan as an entrepreneur (accessible from the page).

* [Functional aspects](#functionalaspects)
   - [Navigation map option 'My Environment'](#mapamientorno)
   - [User interface](#interface)

* [Technical aspects](#technicalaspects)


## <a name="functionalaspects">Functional aspects</a>

The user can access two options from the home page:
* My environment. It allows you to run searches by union and area to locate possible suppliers and potential competitors
* VirtualAssistant. Initializes the data collection to provide relevant information to the user. Guide the wizard to help you make decisions prior to the development of a business plan


### <a name="mapamientorno">Navigation map 'My Environment'</a>

![MyEnvironmentDiagram](images/map_navigation_myEnvironment.png)

### <a name="interface">User interface</a>

For a better understanding of the application flow, we include the FrontEnd flow in the article [User Interface](/IT-Academy-BCN/BusinessAssistantBCN-frontend2/wiki/Interfaz-de-Usuario)


## <a name="technicalaspects">Technical aspects</a>

The backend of the application is built with the Spring Framework in a containerized environment with a multitude of microservices, whose responsibility we detail below:

* **BusinessAssistant-login**. Contains JWT authentication mechanism
* **BusinessAssistant-gencat**. Provides necessary information for the entrepreneur, based on the public APIs of https://analisi.transparenciacatalunya.cat/
* **BusinessAssistant-opendata**. Provides information to find out data about the city environment based on the public API of https://opendata-ajuntament.barcelona.cat/data/es/dataset
* **BusinessAssistant-mydata**. Hosts the user's private area
* **BusinessAssistant-usermanagement**. Handles the management of profiles for access to the application and private areas