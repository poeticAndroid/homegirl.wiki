The Homegirl filesystem consists of a number of named drives, each of which is mapped to a folder on the host system (or a webserver). A file path is constructed like this:

    drivename:directory/subdirectory/filename.ext

**`fs.isfile(filename): confirmed`**  
Return `true` if given filename refers to an existing file.

**`fs.isdir(filename): confirmed`**  
Return `true` if given filename refers to an existing directory.

**`fs.read(filename): string`**  
Read given filename and return its content as a string.

**`fs.write(filename, string): success`**  
Write given string to given filename and return `true` if succesful.

**`fs.delete(filename): success`**  
Delete given filename and return `true` if succesful.

**`fs.list(dirname): entries[]`**  
Read given dirname and return a list of its files and subdirectories (which will end with `/`).

**`fs.drives(): drivenames[]`**  
Get a list of available drives.

**`fs.cd([dirname]): dirname`**  
Get/set the current working directory.

**`fs.mkdir(dirname): success`**  
Create a directory and return `true` if succesful.
