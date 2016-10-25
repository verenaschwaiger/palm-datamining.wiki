# Requirements
## IDE
This project was implemented with RStudio. 

## Packages
In order to run the code, the following packages will have to be installed via the package manager:

* shiny
* data.table
* tm
* wordcloud
* dbscan
* cluster
* RODBC
* stringdist
* dplyr
* klaR
* NbClust
* clusterCrit
* DT
* RWeka

# Preparing Data
Before running one of the applications, you will first have to import the necessary tables from _PALM's_ SQL database and store them in data frames. To accomplish this, go through the following steps:

1. Set up the _PALM_ database according to the instructions provided in the _PALM_ installation guideline.
2. Set up an ODBC connection. For Windows users: open the ODBC manager. Choose, for example, _System-DSN_. Add a new source and configure it as follows: Driver should be an ODBC driver. 

"Data Source Name" and "Description" can be anything. Change the rest to how you have set up the database.
Open _databasetests.R_. Go to line XX and change the listed information according to your ODBC configuration.
3. Run _databasetests.R_ once to import the relevant tables as data frames into your R working environment

# Running Applications
Navigate to an application folder. 
Before running a Shiny application, run the file runfirst.R, which can be found in each folder with a Shiny application.
For Shiny applications, the three important files are server.R (implementation of reactive functions etc.), global.R (will be run first) and ui.R (user interface setup). Any of these can be run with the _Run App_ button to start the application.
