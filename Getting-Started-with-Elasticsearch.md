## Installing elastic search

### All OS

For this part of the course we will be using the cloud version of elasticsearch: 
In order to access the elastic search in the cloud browse to here and create an 
account:
 
* https://www.elastic.co/cloud/as-a-service?elektra=home&storm=banner

* After you have signed up for the 14 day trial make sure you make a note of the following 
  you will need them to load data into your elastic search cluster
* follow the instructions to create a cluster

password: (for example 7i8A5YOHOkbtMUCk0OxuZO0x)
cloud-id: 50e676:dXMtZWFzdC0xLmF3cy5mb3VuZC5pbyQ1MGU2NzY1Mjk5M2M3YWFhNzIxMWM5MGJmMjU4MTgzNyRlMjY4NmYwODg5ZTk2M2U2ZjRhMTA2ZjRkZGU5M2M4ZQ==

user: elastic

elasticsearch endpoint: 

https://50e67652993c7aaa7211c90bf2581837.us-east-1.aws.found.io:9243

## Loading event data into elastic search

We will be logstash(see https://www.elastic.co/products/logstash) to load data into elasticsearch.
You can install logstash on your local computer or use the installation on York server. These instructions 
are for using the york server(although the steps would be very similar on you personal computer). 

## Loading Gdelt Event data

1. Log into the York server. Open a terminal. Using wget, download the following configuration file to your home 
   directory. see example: 
 
   >> wget  https://raw.githubusercontent.com/LeotisBuchanan/yorkuniv/master/elasticsearch-and- 
   kibana/configs/logstash/events-logstash.config
   
2. Create a folder called events_data, Copy your events data into events_data folder. 

3. Using nano, open the file events-logstash.config file using the following command: 
   nano events-logstash.config 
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

Change the hosts value to the url of the elastic cloud instance you created, also update the password to the password for your cloud instance.

Make sure  you save the file. 

7.  You are now ready to load the data into your cloud instance. 

8. Start logstash by running the following command at the terminal: 

   >> logstash -f events-logstash.config --path.data ~/Data/logstash

Make sure you are in the same folder as the events-logstash.config

9. 