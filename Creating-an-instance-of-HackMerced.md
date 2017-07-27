# Creating a single instance of HackMerced
**_This document was created for running HackMerced 2017 Fall's website locally - please update this documentation when HackMerced upgrades!_**

The following steps are a tutorial to have HackMerced running on your computer.

## Prerequisites
To run HackMerced, you need to install the following programs:

* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git/)
* [Node.js](https://nodejs.org/en/download/)
* [ArangoDB](https://www.arangodb.com/download-major/)
* [Yarn](https://yarnpkg.com/en/)

## From Github to Desktop
To get the code onto your computer, do the following.
```
git clone https://github.com/HackMerced/HackMerced.git
```

## Setting up the environment
### Tomoe
Navigate to the `./Tomoe` directory and create a file called `.env`.  You should populate this file with the following content:

```
PORT=1738
DB_URI=http://root:@127.0.0.1:8529
NODE_ENV=development
```

Then run the following commands in your terminal emulator:


```
yarn
```

```
yarn setup
```

Once you have completed running the installer enter the following to start the server:

```
yarn api
```

### HackMerced 2017F Website
Navigate to the `./HackMerced/2017F` directory and create a file called `.env`.  You should populate this file with the following content:

```
COOKIE_SECRET={make a random string that is 32+ characters long}
NODE_ENV=production
TOMOE_URI=http://localhost:1738
FILESTACK_API_KEY={ask an admin for this}
```

Then run the following commands in your terminal emulator:


```
yarn
```


Then run the following commands in two different windows:

```
yarn api (This should already be running for Tomoe. No need to run this command again)
yarn start
```

## Video Reference
[Link](https://asciinema.org/a/uVauhDR6TS0YTZiMscRdG5OlU)