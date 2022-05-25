# Data Transfer Methods
There are several ways of transferring data between the systems. However, the following methods are widely popular.
* Using FTP
* Using APIs

This document highlights the differences between the two methods.

## File Transfer Protocol
File Transfer Protocol (FTP) is a widely used solution, to facilitate file transfers across the internet and network. To transfer the files, provide the username, password, and server address to the client software. The files are then, either uploaded or downloaded to the FTP server. While uploading, the files are transferred from the local machine to the server and while downloading, the files are transferred from the server to the local machine.

![image](https://user-images.githubusercontent.com/105704721/170269494-727511f5-3a55-4aee-92ac-fbda1be56e42.png)

                              Figure 1. Exchanging Data on an FTP Server

### Advantages
* Handles large file transfers
* Establishes data and control connection
* Fast and easy to implement
* No size limitation on a single transfer

### Disadvantages
* No processing of the data
* Less secure
* Real-time updates are not possible

## Application Programming Interface
Application Programming Interface (API) allows the application to interact with an external service using a simple set of commands. The application then interprets that data and gets the required information in a readable way. With an API, any type of data can be transferred to the server. To transfer the data, use one of the requests: POST, PUT, DELETE, or PATCH.

![image](https://user-images.githubusercontent.com/105704721/170270044-76a5f4da-1ad7-43ce-80d1-b491630fb6ad.png)

 
                             Figure 2. Exchanging Data using an API

### Advantages
* Reduced human input error
* Transfers and processes the data
* More secure, in the case of HTTPS
* Faster and reliable response time
* No programming required

### Disadvantages
* Not all APIs are similar

# Conclusion
At our company, the data is transferred using an FTP or an API, depending on your specific needs. If, you have any questions about APIs /FTP, contact [companylink](https://d.docs.live.net/d0c74122a62632af/Desktop/Project/Task%201/demo).