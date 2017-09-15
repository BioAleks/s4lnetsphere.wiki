# Basic method
* Install requirements and download game client
* Setup MySQL, MySQL databases (sql files here: https://github.com/BioAleks/s4lnetsphere/tree/master/sql)
* Download last appveyor build (use debug build)
* Run dotnet auth and after game server (use windows console). Dotnet restore all files
* Go into Auth server directory and edit auth.hjson (change ip and etc)
* Go into Game server directory and do same thing
* Use data extractor tool and extract extract the game files with the extractor, copy the data directory into the game server directory
* Repeat step #4

# Another way
* Do "Basic method" steps #1, #2
* Download "git clone https://github.com/wtfblub/NetspherePirates" and unpack somewhere you want
* Install MS Visual Studio 2017 (update 15.3)
* Compile project in MS VS 17
* Do "Basic method" step #4-8

# Some more info
Sql database files here: https://github.com/BioAleks/s4lnetsphere/tree/master/sql

Or you can create them when compile project in MS VS 17.

You can edit auth.hjson if use Notepad++ for example.

Start game: start.bat file in folder.

First time database automatically filled by server.