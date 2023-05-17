# Welcome to the F.R.I.D.A.Y wiki!

## [Friday.py](https://github.com/just-innovative-bro/F.R.I.D.A.Y/blob/main/Friday.py)


Importing Libraries: The program starts by importing various libraries required for different functionalities such as speech recognition, text-to-speech, web scraping, email sending, image processing, etc.

Class Definitions: Two classes, namely "Person" and "Friday", are defined to store and retrieve the user's name and the assistant's name, respectively.

Function Definitions:

1. speak: This function uses the gTTS library to convert text to speech and save it as an audio file.
1. wish: It greets the user based on the current time and introduces the assistant.
1. jokes: This function generates and speaks a random joke using the pyjokes library.
1. email: Allows the user to send emails by providing the necessary information like email address, password, receiver's email address, and message.
1. quotes: Retrieves and speaks a random quote.
1. news: Fetches the latest news headlines using the News API and speaks them.
1. days: Tells the user the current day.
1. date: Tells the user the current date.
1. screenshot: Takes a screenshot of the screen using the pyautogui library.
1. ask: Uses the Wolfram Alpha API to answer computational questions asked by the user.
1. calender: Opens the Google Calendar in a web browser.
1. note: Allows the user to write a voice note and saves it to a text file.
1. wiki: Searches Wikipedia and speaks a summary of the search result.
1. read_note: Reads the previously saved voice note from the text file.
1. cmd: Opens the command prompt/terminal.
1. ip: Retrieves and speaks the user's IP address.
1. cpu: Provides information about CPU usage and battery status.
1. cam: Opens the front webcam and displays the video feed.
1. stock: Performs a Google search for stock market information.
1. pdf_reader: Reads the content of a PDF file provided by the user.
1. time_now: Tells the current time.
1. support: Opens the link to the software's GitHub repository.
1. youtube: Performs a YouTube video search based on user input.
1. google: Performs a Google search based on user input.
1. route_to: Opens Google Maps with directions to the specified location.
1. wiki_step_mode: Activates a "how to" mode and provides step-by-step instructions.
1. Setup and Introduction: The program includes functions to play startup and introduction audio files.

1. Neural Intents and Mapping: The program uses the Neural Intents library to define and train a model for understanding user queries and mapping them to appropriate functions.


Main Thread: The MainThread class handles the main execution of the program. It includes methods for speech recognition, handling user queries, and running the assistant's responses in the background.

Main GUI: The Main class creates the graphical user interface using the PyQt5 library and connects the UI elements to the corresponding functions.

Application Execution: The program creates an instance of the GUI class, shows the UI, and starts the event loop to execute the application.

Overall, the program combines different functionalities and provides a conversational interface for the virtual assistant "Friday." The user can interact with the assistant by speaking voice commands, and the assistant responds accordingly by performing various tasks such as providing information, opening websites, sending emails, and more.

## [FridayUI.py](https://github.com/just-innovative-bro/F.R.I.D.A.Y/blob/main/FridayUI.py)

1. Importing necessary modules:

* sys: Provides access to system-specific parameters and functions.
* QtCore, QtGui, QtWidgets from PyQt5: Modules for GUI development.
2. The UiFriday class is defined, which represents the program's GUI. It has the following attributes:

* pushButton_2, pushButton: Variables to store references to the two buttons in the GUI.
* label: Variable to store a reference to a label in the GUI.
* centralwidget: Variable to store a reference to the central widget of the GUI.
3. The setup method is defined within the UiFriday class. It configures the GUI elements and sets their properties:

* It takes a friday parameter, which represents the main window of the application.
* Sets the size and properties of the main window.
* Creates the central widget and sets its properties.
* Adds a label to the central widget and sets its properties, such as size and image.
* Adds two buttons to the central widget and sets their properties, such as size, font, background color, and text.
* Sets the central widget as the main widget of the friday window.
4. The translate method within the UiFriday class is responsible for setting up the text and icon for the GUI elements:

* It takes the friday parameter, representing the main window.
* Uses the _translate method to set the window title, icon, and button text.
5. The __main__ block:

* Creates an instance of the QApplication class, which manages the GUI application's control flow.
* Creates the friday window as an instance of QMainWindow.
* Creates an instance of the UiFriday class and calls its setup method, passing the friday window.
* Shows the friday window.
* Starts the event loop by calling app.exec_(), which runs the application until the user closes the window or exits the program.

Overall, this code sets up a simple GUI window with a label and two buttons, allowing the user to initialize or terminate a program called "FRIDAY".