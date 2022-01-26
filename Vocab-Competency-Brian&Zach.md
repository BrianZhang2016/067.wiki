* Binary/Hexadecimal, Bit, Nibble, Byte

![](https://sites.google.com/site/sjsuee30s17/_/rsrc/1480385457489/franksnotes/70-binary-bit-logic/decimal_binary_hex.gif?height=320&width=236)`

Binary: System of numbers usually consists of 1's and 0's

Hexadecimal: Base 16 system which is used to display characters and numbers

Bit: Basic unit for computing. The smallest piece of code. Usually displayed as 1 or 0. 1 being on and 0 being off.

Nibble: A group of 4 bits

Byte: A group of 8 bits
* Data, Data Abstraction

```
 {% for row in image.data[:256+1] %}
              <tr>
                <td>{{loop.index}}</td>
                <td>{{row}}</td>
                <td>{{image.hex_array[loop.index - 1]}}</td>
                <td>{{image.binary_array[loop.index - 1]}}
              </tr>
              {% if loop.index > 256 %}
              <tr><td>...</td><td>truncated</td><td>...</td><td>...</td></tr>
              {% endif %}
```

Data: Information that's stored and processed 

Data abstraction: Reduces the body of data to have a simpler display or the entire code. Ex: RGB Binary
* Lossless/Lossy Compression

Lossless: Doesn't Lose data when compressed. Can replicate original code perfectly

Lossy: Losses some data when compressed. Can not replicate original code perfectly. Ex: JPEG
* Metadata

Metadata: Data that displays data from other data
* Computer Network, Parallel/Distributed computing

![](https://www.researchgate.net/profile/Muhammad-Ashraf-52/publication/331373674/figure/fig1/AS:730820847345669@1551252676887/Distributed-vs-Parallel-Computing-2-Related-Work-The-first-widely-used-distributed.png)

Computer Network: A computer having the ability to connect with other computers to exchange data

Parallel Computing: One single computer working on many different tasks

Distributed computing: Many different computers working together on a task
* Protocol, TCP/IP, HTTP, GET, POST

```
@app_starter.route('/covid19', methods=['GET', 'POST'])
def covid19():
    url = "https://corona-virus-world-and-india-data.p.rapidapi.com/api"
    headers = {
        'x-rapidapi-key': "dec069b877msh0d9d0827664078cp1a18fajsn2afac35ae063",
        'x-rapidapi-host': "corona-virus-world-and-india-data.p.rapidapi.com"
    }
```

Protocol: A list of steps and constraints to follow when something happens

TCP (Transmission Control Protocol): The process where data is sent to an IP. Transfer data across the internet.

IP (Internet Protocol): Unique address that can receive data

HTTP (HyperText Transfer Protocol): Allows communication data to transfer between users and servers. Uses GET&POST

GET: Provides data, even in URLs. Gets data from somewhere. EX: Getting data from rapidapi

POST: Sends data directly to the server instead of the URL
* Library, Dependencies, Import

```
# import "packages" from flask
from flask import request
from flask import render_template
import json
import requests
from __init__ import app
from crud2.crud_app import app_crud1
from crud2.crud_app import app_crud1
from crud2.app_crud_api import app_crud_api
```

Library: Collection of resources (data) used in programs

Dependencies: A piece of code that is important in another part of the code. Other codes _depends_ on it 

Import: Grating access for a code to access another code. Using another code to improve your code
* Web API, REST, FETCH, Async, Request, Response

Web API: An Application Programming Interface is a interface that provides communication between software applications. On our website, it is used to access data from a database. 

![](https://user-images.githubusercontent.com/37047405/150419295-b6045482-06b7-4283-b7be-2a62772b8480.png)

![](https://user-images.githubusercontent.com/89223570/150596153-f53349c3-768c-460f-a264-5e6ee8c690d6.png)

REST: Representational State Transfer is a system/style that provides standards in order for computer systems to communicate (constraints). It is used to GET, PUT, POST and DELETE data types.

![](https://cttcnet.typepad.com/.a/6a00d83453984169e20240a505d53e200b-pi)

FETCH: FETCH is the asynchronous accessing as well as manipulation across a network. Getting info for program.

![](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Fetching_data/moderne-web-site-architechture@2x.png)

Async: An asynchronous operation can move to new tasks before old ones are completed. 

![](https://www.baeldung.com/wp-content/uploads/sites/4/2020/07/sync.png)

Request: A request is when a computer requests data (communication in network).

Response: A response is when a computer responds to a request for data. 

![](https://miro.medium.com/max/573/1*bx2bWzqeKCBndthiLGMK5g.png)

* Blueprints : A blueprint is used as an organization for flask applications (simple). Used to simplify large applications that contain templates, static templates, and py files. 

![](https://uploads.gravitatedesign.com/legacy/blueprint_for_coding.jpg)

* MVC: A model/view/control is a design pattern that is used to represent the relationship between user interfaces and databases. Model is for data logic, the view is for transferring the data from the model to the user, the controller is used to change the view when the data changes. 

![](https://www.tutorialspoint.com/mvc_framework/images/model_view_controller.jpg)

* Code Sequence, Procedures/Functions, Procedural Abstraction

Code Sequence: A code sequence is a basic algorithm, where instructions/steps and executed in order (multiple). 

![](https://www.researchgate.net/profile/Tivadar-Szemethy/publication/220369137/figure/fig2/AS:305629781610504@1449879226865/Example-E-Code-sequence.png)

Procedures/Functions: A procedure is a module of code that executes a task that is referenced in a larger body of source code. Functions are used to output given different inputs. 

![](https://examradar.com/wp-content/uploads/2016/10/Fig.-1.1-Structure-of-procedural-oriented-programs.png)

Procedural Abstraction: Abstraction is the process of simplifying code. You may do this by ignoring little details. Procedural abstraction is when you generalize using variables.

![](https://i.ytimg.com/vi/1eSCCQPBqP0/maxresdefault.jpg) 

* OOP, Class, Attribute, Method, Object

OOP: Object Oriented Programming are models that focus on objects. 

![](https://res.cloudinary.com/practicaldev/image/fetch/s--yR9z_YIG--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/q926dojhwqyfbbban1qp.png)

![](https://user-images.githubusercontent.com/89223570/151258582-a5b81cdb-5ccc-4a53-a751-c17c89fb686b.png)

Class: A class creates object in OOP, objects don't have to have variables that apply to the whole program. 

![](https://raw.githubusercontent.com/ArjitS1/Raw/master/Student.jpg) 

Attribute: An attribute is data stored within a class. Attributes are used to represent qualities/states of the class. Attributes can be changed to change the function. 

![](https://public.support.unisys.com/aseries/docs/ClearPath-MCP-19.0/86000502-416/86000502-416/images/009130_web.jpg)

Method: A method is a procedure that is part of a class, which is in an object within that class. They are used and reused at any point. 

![](https://mathbits.com/JavaBitsNotebook/Methods/methoddiagram.jpg)

Object: An object is an abstract data type that represents a referenced code. It can have different attributes. 

![](https://res.cloudinary.com/practicaldev/image/fetch/s--yR9z_YIG--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/q926dojhwqyfbbban1qp.png)

* CRUD: (Storage App) Create/read/update/delete are the functions of a data base. 

![](https://s33046.pcdn.co/wp-content/uploads/2018/12/word-image-228.png)

* Sort: Sort is the reorganization of items within a defined order. 

![](https://www.freecodecamp.org/news/content/images/2020/04/sort-method.png)

* Search-Linear: A linear search is the finding of a element within a list in order. 

![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/Linear-Search.png)

* Search Binary: An algorithm to find item by cutting list in half (list). 

![](https://www.geeksforgeeks.org/wp-content/uploads/Binary-Search.png)