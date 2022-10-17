# Welcome to the bkya-pokemon wiki!
## Here's a diagram with the architecture for the API.
![Screenshot from 2022-10-16 18-12-16](https://user-images.githubusercontent.com/51211089/196063815-239d93c8-e3b1-4c7e-a725-50bd3cf826f6.png)

The architecture is composed by three main layers with similar references to the MVC Software Architecture:
- App/URLs: Here’s located the code endpoints functions to manage the HTTP Methods. This layer receives the user requests and establishes communications with the service layer.
- Services: This layer is a communications intermediary between the business logic and Apps/URLs. This layer manages all available services.
- Domain: On this layer is only located the business logic, and has direct communication with the Services layer. This layer validates the 
Pokemon locations and returns the Pokemon’s information for each location area.

The idea for this design is to isolate the layers dependencies to generate an adaptability and escalable API. With a simple way to read and use the code.

## API Features
- Receive a payload to the Pokemon locations in which we want to search for Pokemons in the Kanto Pokemon Region.
- Verify if the locations exist in the KANTO Pokemon Region.
- From the provided locations, find all the available areas.
- From the provided locations, get information on the different Pokemons that will be present and return the information in JSON format.
- Also recommend the best areas to find the most diverse group of Pokemons.

## Made it with:
- Python version : 3.10.5
- [FastAPI](https://fastapi.tiangolo.com/) 
- [PokeApi](https://pokeapi.co/docs/v2)

## Browser supported
- Google Chrome
