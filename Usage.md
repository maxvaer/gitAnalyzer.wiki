# Usage
The gitAnalyzer tool can be used in two different modes:
 
## Crawl
The crawl mode can be called using the `crawl` subcommand like `gitAnalyzer crawl`.  
This mode will crawl all publicly available GitHub repositories and save the following metadata   
to a local MariaDB database:
 - **URL**: The GitHub Git URL of the repository.
 - **ID**: A numeric ID of the repository.
 - **CreationDate**: Is the timestamp when the repository was created.
 - **ForkCount**: The count of how often this repository was forked.
 - **Size**: The size of the repository in bytes.
 - **Stars**: The stars count this repository has gained.
 - **UpdateDate**: Timestamp of the last time the repository was updated.
 - **Language**: Primary programming language used inside the repository.
 - **CommitCount**: Total number of commits inside the git commit history of the repository.  

The credentials for the database connection can be set via the *./config.env* file.  
As the crawl mode fetches metdata from the GitHub-API a [Private Access Token (PAT)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)  
is needed for the crawl mode to function. The PAT can be set inside the *./config.env* file.  
If already some data is present, the data can be inserted into the database using the   
`--file` or `-f` flags followed by the path of the file.    
Once some data is saved into the database SQL-queries can be used to retrieve  
appropriate data like:  
`SELECT URL FROM repos WHERE language="java" INTO OUTFILE "./urls.csv";`  
This query selects all URLs of repositories where the primary language of the repository
is JavaScript.   
The results are written to `./urls.csv`.

## Run
After some GitHub Git URLs are saved inside the `./urls.csv`, the `run` subcommand can be   
used to scan and analyse these repositories. The run module will clone the given repositories   
and execute the loaded templates on them. The results of the templates can be found inside   
the `./results` directory.

A scan can be started like:
```console
gitAnalyzer run -f log4shell
```

The following flags can be set for the `run` mode:  

| Flags               | Usage                                  | Description                                                               |
|---------------------|----------------------------------------|---------------------------------------------------------------------------|
| --filter / -f       | gitAnalyzer run -f javascript          | Only include templates with "javascript" inside the tags.                 |
| --url-file / -u     | gitAnalyzer run -u ./repos.csv         | Load GitHub Git URLs from another file (default: urls.csv).               |
| --templates / -t    | gitAnalyzer run -t ./custom_templates/ | Load templates from a custom direcotry (default: ./templates/)            |
| --excluded / -e     | gitAnalyzer run -e log4shell           | Names of excluded templates.(comma seperated)                             |
| --results / -r      | gitAnalyzer run -r ./custom_results    | Saves the results to a custom directory                                   |
| --worker-count / -c | gitAnalyzer run -c 8                   | Set the number of concurrent workers in the worker pool (default: 5).     |
| --keep-data         | gitAnalyzer run --keep-data            | Don't remove the repositories once the scan is finished (default: false). |
| --verbose           | gitAnalyzer run --verbose              | Show verbose output (default: false).                                     |

## Web-UI
To be able to use the Web-UI to monitor the current scan  
and edit or create a template,  
run the following commands:

Change into frontend folder:
```console
cd ./frontend
```

Install dependencies:
```console
npm install
```

Start the Web-UI
```console
npm run start
```
The Web-Ui will be available at: http://localhost:3000
