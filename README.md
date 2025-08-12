# Temperature Converter: Factory Method Pattern in Java

This project is a simple **temperature conversion program** built in Java. It uses the **Factory Method design pattern** to create different temperature objects (Celsius, Fahrenheit, Kelvin) without a lot of complicated code.

The core of the program is the **`TempFactory`** class, which is responsible for creating all the temperature objects. This keeps the code that makes the objects separate from the code that uses them.

All temperature types implement a shared **`TemperatureInterface`**. This ensures they all have the same basic functions, like converting to other scales. This makes it easy to add new temperature types in the future.

This design shows a good understanding of **object-oriented principles** and how to create flexible, scalable software.

---

## Project Advancement Ideas

* **User Interface**: Add a graphical user interface (GUI) to make the program more user-friendly. This would involve buttons, text boxes, and a visual display.
* **Error Handling**: Improve the program to handle bad inputs, such as non-numeric values.
* **File I/O**: Add the ability to read temperature data from a file and save the converted results to a new one.
* **Web API**: Turn the conversion logic into a web service. This would allow other applications to use the program's functionality, and it would be a great way for a frontend developer to practice fetching data from an API.
