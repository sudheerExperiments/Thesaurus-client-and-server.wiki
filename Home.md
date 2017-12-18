### Goal: The goal of this project is to demonstrate client-server program which retrieves synonyms from the database using multi-threaded approach. ###

## Setup and installation:

1. To execute this project, python3 interpreter, libraries and Pycharm IDE (PyCharm 2017.2.2 (Build #PY-172.3757.67)) are necessary.

Download the necessary files from the below links:

**Python v3.6.2:** [Python v3.6.2](https://www.python.org/downloads/)

### Pycharm community IDE:

[PyCharm](https://www.jetbrains.com/pycharm/download/#section=windows)

Install python3 and Pycharm IDE. After installation, open select interpreter as python3 in Run/Debug configuration as shown below.

![alt text](https://github.com/sudheerExperiments/Thesaurus-client-and-server/blob/master/Images/PyCharm1.jpg)


2. Interface for this project is designed using a library called ‘appJar’, which provides various simple widgets to design interface in an easier way. 

The ‘appJar’ library is included as part of the project and doesn’t require any additional installation. In case the library is needed, download appJar.py from the below link and add it to project directory.

### AppJar download link:

[AppJar](http://appjar.info/)

** Note: The project should be executed only in Python3 and doesn’t work in python2.7. I recommend checking python version before testing the project. **

The python version can be checked by running the below command in command line

`python --version`

## Test project using IDE:

### Run Server (Using IDE):

First, run *Server.py*. Right-click on the file or in the code window and select *Run*.

The program will display a message *New connection initiated* which indicates that the program is executed successfully and is ready to accept clients.

The program can also be executed simply by clicking *Ctrl + Shift + F10*.

![alt text](https://github.com/sudheerExperiments/Thesaurus-client-and-server/blob/master/Images/PyCharm2.jpg)

2. After running Server.py run Client.py. Right click on *Client.py* in the project explorer or in the code window and select *Run*.

![alt text](https://github.com/sudheerExperiments/Thesaurus-client-and-server/blob/master/Images/PyCharm3.jpg)

After running, a status message ‘New connection start’ will be displayed in the console and will pop-up a user interface as shown below.

![alt text](https://github.com/sudheerExperiments/Thesaurus-client-and-server/blob/master/Images/PyCharm4.JPG)

### Run multiple clients (Using IDE):

Run ‘Client.py’ multiple times in separate consoles. This will open a separate connection to the clients and will provide a separate user interface for each client.

The total number of clients currently connected to server will be displayed in ‘Server.py’ the console as shown below.

![alt text](https://github.com/sudheerExperiments/Thesaurus-client-and-server/blob/master/Images/PyCharm5.jpg)


In the above screenshot, three client processes are connected to the server. They are able to exchange to and fro information simultaneously.

## Run program (Using Command line or Terminal):

To execute the project from the terminal, please follow the below instructions.

First, run *Server.py* in a new terminal using the command: `python3 Server.py --default`

Once the process executes, it will display a message ‘New connection initiated’ as shown in below screenshot.

After executing, the program will display a message ‘New connection initiated’ in the terminal. This indicates that the program is executed successfully and is ready to accept clients.

Then run *Client.py* in a new terminal by using the command: python3 Client.py --default`


After running the *Client.py* program, the client program display ‘New connection start’ and will pop-up a user interface as shown below. This indicates that the client program is running perfectly.


## Run multiple clients (Using Command line or Terminal):

To run multiple clients at the same time, run the program *Client.py* in separate terminals. If the client establishes a connection to the server successfully, the total number of clients connected will be displayed in ‘Server.py’ terminal.

## Input file format:

To demonstrate this project a database text file **Thesaurus.txt** is created with certain words and synonyms. The program only accepts the below inputs. If it doesn’t find any matching word in the database, it returns an appropriate error.

## Words accepted:

```
Abandon, ANT, Abandoned, Babble, Babel. Back, Backbiter, Backslider.

**Expected output: **

The program will display 9-10 synonyms for each word entered in the text box.
```

## Description:

The server is multi-threaded and accepts up to five clients simultaneously which enables the server to handle five clients at once. The server program executes each client as a separate thread. 

The project is structured into three separate programs.

1. Server.py (Server program)
2. Client.py (Client program)
3. Thesaurus.txt (Database)

### Server:

The top-level functionality of server is that it accepts input from the client, then processes it and returns output to the client. The advantage of server and client design is that both the client and server might reside on the same system or can be present on different systems which are miles apart and can reside on any system on the planet. In order to communicate in such conditions, TCP protocol is used to communicate between client and server. 

The server first initializes a server socket with an IP address and Port number, which allows connections with different clients. The socket in physical terms can be related to as electrical sockets, which can be used to plug different devices. The only difference here is it is used to transfer data to and fro from server and client.

In this project, the server uses a socket object ‘new_socket’ with IP address ‘127.0.0.1’ and port number ‘2345’. When a new client connects to this socket, it uses its address to communicate with it in future.

Once the server receives the message (Search string), it searches for a match in the database and returns synonyms to the client search string. 

To facilitate concurrent clients, the server uses multi-threading approach, which runs each client as a separate thread. This threading mechanism is implemented by using Thread method in the Threading package in python.

### Client:

In this project, the *Client.py* is designed to be the client process, which serves both as interface and a client program. It is used to handle input and output operations also.

To connect to the server, the client program uses a new socket, with IP address ‘127.0.0.1’ and port number as ‘2345’ and connects to the server with the socket.

Using this socket client connects with server and exchanges messages to and fro. 

The interface consists of two text boxes, ‘Enter word’, in which the user enters a search string and ‘Thesaurus’, in which the client displays output to the user.

>E.g.  Enter word; Backslider

After entering a text string in input text box, and click on ‘submit’ button, the client process sends the message to the server. The server then processes the message and sends synonyms to the search string as shown below.

```
Thesaurus: Recreant, apostate, renegade, deserter, abjurer.
```

The `Clear` button in this program is used to delete the previous search and is used to search again.

### Thesaurus.txt:

In this project, *Thesaurus.txt*  is used as backend database to stores words and their relevant synonyms.

```
Format of words and synonyms in database:

<Word> : <Synonym 1>, <Synonym 2> ........ up to 9 or 10 words
```

## Limitations:

1. The server will accept only up to five connections.
2. The server handles only words defined in the database. If the wrong text is entered, the server handles it and displays the error in console. The server has to be restarted after such operation. 

## References:

### Server:

* [Tutorial to implement Client-Server program using TCP](https://www.youtube.com/watch?v=XiVVYfgDolU&t)

* [Multi-threaded approach tutorial](https://stackoverflow.com/questions/23828264/how-to-make-a-simple-multithreaded-socket-server-in-python-that-remembers-client)

* [Error correction reference](https://stackoverflow.com/questions/35993734/python-tcp-client-connection)

### Client:

* [AppJar library installation tutorial](http://appjar.info/)

* [TCP client program sample](https://stackoverflow.com/questions/35993734/python-tcp-client-connection)