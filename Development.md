# Development
This is a little guide regarding the tech-stack of gitAnalyzer.
## Modules
The business logic of gitAnalyzer is split into multiple modules  
for separation of concerns:
* [Crawlermodule:](https://github.com/maxvaer/gitAnalyzer/blob/main/internal/Modules/Crawlermodule.go)
Houses the complete code of the crawler mode.
* [Commandmodule:](https://github.com/maxvaer/gitAnalyzer/blob/main/internal/Modules/Commandmodule.go)
Contains all function needed to execute the commands of the loaded templates.
* [Filehandlingmodule:](https://github.com/maxvaer/gitAnalyzer/blob/main/internal/Modules/Filehandlingmodule.go)
The Filehandlingmodule provides all functions related to reading data from or persisting data  
to a file.  
Also the Filehandlingmodule contains a function, to search files using a regular expression.
* [Repomodule:](https://github.com/maxvaer/gitAnalyzer/blob/main/internal/Modules/Repomodule.go)
All functions regarding interaction with repository objects can be found in this module.  
This includes functions to clone, open or delete a repository or checkout a commit.
* [Templatemodule:](https://github.com/maxvaer/gitAnalyzer/blob/main/internal/Modules/Templatemodule.go)
The Templatemodule encloses functions regarding the management and execution of   
the loaded templates.
* [Scannermodule:](https://github.com/maxvaer/gitAnalyzer/blob/main/internal/Modules/Scannermodule.go)
The scannermoudle contains the [run function](https://github.com/maxvaer/gitAnalyzer/blob/main/internal/Modules/Scannermodule.go#L96),  
which is the entrypoint to start a new scan. It also contains the [webServer function](https://github.com/maxvaer/gitAnalyzer/blob/main/internal/Modules/Scannermodule.go#L20),  
which starts the webserver to communicate with the Web-UI.

[Interfaces](https://gobyexample.com/interfaces) are used to model the dependencies between the modules.

## Used Packages/Frameworks
* [Cobra](https://github.com/spf13/cobra) and [Viper](https://github.com/spf13/viper) are used to implement the cli functionality of gitAnalyzer.
* [Mockify](https://github.com/brianmoran/mockify) is used to generate the mocks used for testing, based on the interfaces.
* [Testify](https://github.com/stretchr/testify) is used to create the test suites and unit tests.
* [YAML](https://github.com/go-yaml/yaml) is used to load the templates from yaml files.
* [Go-git](https://github.com/go-git/go-git) is used to clone and open the repositories.
* [go-github](https://github.com/google/go-github) is used to query and fetch the metadata using the crawler.
* [Go CSV](https://github.com/gocarina/gocsv) is used to read and write the result csv files.
* [Echo](https://github.com/labstack/echo) this webserver is used for communication with the Web-UI
* [next.js](https://nextjs.org/) is used for the implementation of the Web-UI.