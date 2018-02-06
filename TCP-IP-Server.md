# Introduction
The TCP/IP Server connects with the two clients on the field (The RFID Transponder and the 2D Scanner). The implementation is made in the class **ThreadedServer**. The implementation of the class is then responsible for the creation of the two other objects (the clients) once they have connected to the server. The two clients are then declared as members of the class **ThreadedServer**. The purpose behind this idea is to be able to access the clients as objects once instanciated in the ThreadedServer class.

# Implementation
