# Back-end
In this section, you find the explanation about all PigWin's back-end code.

##  File's structure

![Server structure](https://media.discordapp.net/attachments/667043509387264004/1163921686626832404/Diagrama_en_blanco.png?ex=6541558a&is=652ee08a&hm=8b8ebb85147c5f88f908c98d4f8920b4b333f15cb0baeb8895f34a729241eaea&=&width=243&height=442)

## General config's file

 - **Package.json**
		  This code is a package.json file for a Node.js application. It contains information about the application, such as its name, version, description, main file, scripts, keywords, author, license, dependencies, and development dependencies.
		  
 - **env_files**
	 The dotenv module, which is a Node.js module that loads environment variables from a .env file. Environment variables are used to store sensitive information, such as database passwords, outside of the code. This helps to protect the information from being exposed if the code is leaked or compromised.
	 
## Paths / Directories in src
 - **routes**
Configuration about express server's routes. These routes will be used to handle requests to the endpoints.
 - **models**
Javascript's objects that it works as templates. Commonly these templates are used with *controllers*.
 - **controllers**
Functions or process, where commonly it manipulate data base's data, These functions return values or responses that it will send through routes.  