# Introduction
The TCP/IP Server connects with the two clients on the field (The RFID Transponder and the 2D Scanner). The implementation is made in the class **ThreadedServer**. The implementation of the class is then responsible for the creation of the two other objects (the clients) once they have connected to the server. The two clients are then declared as members of the class **ThreadedServer**. The purpose behind this idea is to be able to access the clients as objects once instanciated in the ThreadedServer class.

# Implementation
The station inherits from the class ```threading.Thread ``` and runs in a separte thread. The created objects (the clients) are then instantiated and started in an own thread. This was done with the purpose of not blocking the thread with the `listen`command from the TCP/IP Server. The Server listens for connections, connects to clients, instanciate them and then continues searching for further connections. To restrict the clients the maximum number of possible connections was set to be two.

### Parameters
The IP Address and the Port and fixed and not assigned through **DCHP**. The Adress was chosen in accordance to the clients so that they are all (server and clients) in the same network. The Adress was defined then as follows:

* IP Address: @10.100.25.121@
* Port: @2113@

And repeat

```
until finished
```

End with an example of getting some data out of the system or using it for a little demo

## Running the tests

Explain how to run the automated tests for this system

### Break down into end to end tests

Explain what these tests test and why

```
Give an example
```

### And coding style tests

Explain what these tests test and why

```
Give an example
```

## Deployment

Add additional notes about how to deploy this on a live system

## Built With

* [Dropwizard](http://www.dropwizard.io/1.0.2/docs/) - The web framework used
* [PyQt](https://wiki.python.org/moin/PyQt) - Python bindings for the Qt cross-platform GUI/XML/SQL C++ framework

## Contributing

Please read [CONTRIBUTING.md](https://gist.github.com/PurpleBooth/b24679402957c63ec426) for details on our code of conduct, and the process for submitting pull requests to us.

## Versioning

Used was [Github](https://github.com/) for versioning and management. For the versions available, see the [tags on this repository](https://github.com/angelusmx/RFID_Station/). 

## Authors

* **Angel Canizales** - *Initial work* - [PurpleBooth](https://github.com/PurpleBooth)

See also the list of [contributors](https://github.com/your/project/contributors) who participated in this project.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details

## Acknowledgments

* Hat tip to anyone who's code was used
* Inspiration
* etc