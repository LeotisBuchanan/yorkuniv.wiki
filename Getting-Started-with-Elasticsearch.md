## Installing elastic search

### All OS

For this part of the course we will be using the cloud version of elasticsearch: 
In order to access the elastic search in the cloud browse to here and create an 
account:
 
* https://www.elastic.co/cloud/as-a-service?elektra=home&storm=banner

* After you have signed up for the 14 day trial make sure you make a note of the following 
  you will need them to load data into your elastic search cluster
* follow the instructions to create a cluster

## Loading event data into elastic search

We will be logstash(see https://www.elastic.co/products/logstash) to load data into elasticsearch.
You can install logstash on your local computer or use the installation on York server. These instructions 
are for using the york server(although the steps would be very similar on you personal computer). 

## Loading Gdelt Event data

1. Log into the York server. Open a terminal. Using wget, download the following configuration file to your home 
   directory. see example: 
 
   >> wget  https://raw.githubusercontent.com/LeotisBuchanan/yorkuniv/master/elasticsearch-and- 
   kibana/configs/logstash/events-logstash.config
   
2. Create a folder called events_data, copy your events data into events_data folder.
   - you can download sample data from here: http://data.gdeltproject.org/gdeltv2/20180428020000.export.CSV.zip. 
   - using the following command
     - wget http://data.gdeltproject.org/gdeltv2/20180428020000.export.CSV.zip
     - unzip the file and rename it to events.csv 

3. Using nano, open the events-logstash.config file using the following command: 
           >> nano events-logstash.config 
4. Update the following section in the config file

           input {
                file {
                    path => "/Users/yardman/development/york_university/yorkuniv/data/events_data/*.csv"
                    start_position => "beginning"
                    sincedb_path => "/dev/null"
                    }

            } 
5. Currently the _path_ is set to the data on my computer, change the path so that it points to the events_data 
   folder you just created. 

6. Next update the output section of the config file:

   output {

                        elasticsearch {
                        hosts => "https://bbae3e2c87ebad52797057e4bf867ab7.us-central1.gcp.cloud.es.io:9243"
                        user => "elastic"
                        password => "32JDIr5lFONFUsCF0RQAOVwG"
                        index => "events"
                        
                        }

                    stdout{}

                    }

Change the hosts value to the endpoint url of the elastic cloud instance you created, also update the password to the password for your cloud instance.

Make sure you save the file. 

7.  You are now ready to load the data into your cloud instance. 

8. Start logstash by running the following command at the terminal: 

   >> logstash -f events-logstash.config --path.data ~/Data/logstash

Make sure you are in the same folder as the events-logstash.config

9. Please note, by default logstash will wait for more data after it is done processing the file.  You can safely close the process with CTRL + C once it has reached the end of the file.  It also keeps track of what data has already been processed so if you run it against the same file twice it will only load new data.  It won't load the same data twice unless you choose a different "path.data" or delete the sincedb records in that folder. 

## Loading the cameocodes or mentions. 

Repeat the above instructions to load the cameocodes or mentions data in your cloud instance. 
The respective config files can be found here: 

[Logstash Configs](https://github.com/LeotisBuchanan/yorkuniv/tree/master/elasticsearch-and-