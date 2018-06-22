url: https://4d07554850c1408fa6c351e2d48770ce.us-east-1.aws.found.io:9243
password: 0Zx8QStdDG4wQUauNiE9HQ4a

## Installing elastic search

### All OS

https://github.com/LeotisBuchanan/yorkuniv/wiki/Getting-Started-with-Elasticsearch

- Install Postman: go here https://www.getpostman.com/

For this part of the course we will be using the cloud version of elasticsearch: 
In order to access the elastic search in the cloud browse to here and create an 
account:
 
* https://www.elastic.co/cloud/as-a-service?elektra=home&storm=banner
https://4d07554850c1408fa6c351e2d48770ce.us-east-1.aws.found.io:9243
0Zx8QStdDG4wQUauNiE9HQ4a

* After you have signed up for the 14 day trial make sure you make a note of the following 
  you will need them to load data into your elastic search cluster
* follow the instructions to create a cluster

## Loading event data into elastic search

We will be using logstash(see https://www.elastic.co/products/logstash) to load data into elasticsearch.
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

## Creating and index in kibana

1. Browse to the kibana application. The link to the kibana application can be found in endpoints section of your elastic cloud instance.

2. Click the discover link in the kibana interface

3. Create and index call events

## Searching Your indexed data

### Reference:
1. https://www.elastic.co/guide/en/elasticsearch/reference/current/_executing_searches.html

We will perform all the searches in dev tools section of kibans

The search API allows you to execute a search query and get back search hits that match the query. The query can either be provided using a simple query string as a parameter, or using a request body.

URI Search: 

   GET events/_search?q=actor1type1code:CRM

Request body Search:

The search request can be executed with a search DSL(domain specific language), 
which includes the Query DSL,see
[DSL](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html)

Example: 
This query will return all the documents in events index.

       GET /events/_search
       {
         "query": { "match_all": {} }
       }


      GET /events/_search
      {
        "query": { "match_all": {} },
        "size": 1
      }

     GET /events/_search
     {
       "query": { "match_all": {} },
       "from": 10,
       "size": 10
     }

    GET /events/_search
    {
      "query": { "match_all": {} },
      "_source": ["actor1type1code"]
    }

   GET /events/_search
   {
      "query": { "match_all": {} },
      "_source": ["actor1type1code","actor2geo_adm1code"]
   }

## Filtering Results

This example uses a bool query to return all events with goldsteinscale between 0 and 3, inclusive. In other words, we want to find events  with a goldsteinscale that is greater than or equal to 0 and less than or equal to 3
```json
GET /events/_search
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "range": {
          "balance": {
            "gte": 0,
            "lte": 3
          }
        }
      }
    }
  }
}
```
## Loading the cameocodes or mentions. 

Repeat the above instructions to load the cameocodes or mentions data in your cloud instance. 
The respective config files can be found here: 

[Logstash Configs](https://github.com/LeotisBuchanan/yorkuniv/tree/master/elasticsearch-and-