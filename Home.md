# Welcome to the bkya-pokemon wiki!
## Here's a diagram with the architecture for the API.
![Screenshot from 2022-10-16 18-12-16](https://user-images.githubusercontent.com/51211089/196063815-239d93c8-e3b1-4c7e-a725-50bd3cf826f6.png)

The architecture is componed by three main layers and is based from MVC Software Architectures:
- App/urls: Where live the endpoints functions to manage the HTTP Methods. This layer can receive the user requests and establish a communications with service layer.
- Services: This layer is and midle communication with the business logic and Apps/urls. It's to manage whole services available.
- Domain: On this layer only live the business logic, only have communication with Service layer. On this layer it is validate the Pokemon locations and return the Pokemons information for each location area.

The idea for this design is  isolate the layers dependencies to generate an adaptability and escalable API. With a code simple to read.

Main Function of this API
- Receive a payload to the Pokemon locations in which you want to search for Pokemons in Kanto Pokemon Region
- Verify if the  locations exist in the KANTO Pokemon Region
- Find all areas within the locations provided.
- Get information on the different Pokemon that will be present at locations provided
- Return the information in JSON format.
- Also Recommend the best area to find the most diverse group of Pokemon.

## Made with:
- Python version : 3.10.5
- [FastAPI](https://fastapi.tiangolo.com/) 
- [PokeApi](https://pokeapi.co/docs/v2)
