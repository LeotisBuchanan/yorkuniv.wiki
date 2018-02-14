Sample Elastic Search query

GET /_search
{
    "query": {
        "query_string" : {
            "fields" : ["city.*"],
            "query" : "this AND that OR thus"
        }
    }
}


GET /eventcode/_search?q=cameoeventcode:42

GET /eventcode/_search 
{
    "query":{
      
      "term":{ 
          "cameoeventcode":100
      }
      
    }
  
}

GET /eventcode/_doc/_count 
{
    "query":{
      
      "term":{ 
          "cameoeventcode":100
      }
      
    }
  
}

POST /eventcode/_search?size=0
{
   "aggs":{ 
     
      "avg_code": {"avg":{"field":"cameoeventcode"} 
     
   }
  
}}


POST /events/_search?size=0
{
   "aggs":{ 
     
      "avg_mentions": {"avg":{"field":"nummentions"} 
     
   }
  
}}
	nummentions


POST /events/_search?size=0
{
   "aggs":{ 
     
      "unique_actor": {"cardinality":{"field":"nummentions"} 
     
   }
  
}}


POST /eventcode/_search?size=0
{
   "aggs":{ 
     
      "code_count": {"cardinality":{"field":"cameoeventcode"} 
     
   }
  
}}


POST /eventcode/_search?size=0
{
   "aggs":{ 
     
      "code_stats": {"extended_stats":{"field":"cameoeventcode"} 
     
   }
  
}}

POST /events/_search?size=0
{
   "aggs":{ 
     
      "code_stats": {
        "extended_stats":{"field":"nummentions"} 
     
   }
  
}}


POST /eventcode/_search?size=0
{
   "aggs":{ 
     
      "code_stats": {"max":{"field":"cameoeventcode"} 
     
   }
  
}}


GET /events/_search 
{ 
  "query" : 
  { "constant_score" : { 
    "filter" : { 
      "term" : { "actiongeo_adm1code" : "RS"}
      } 
    } 
    
  } 
  
}

GET /eventcode/_search?q=cameoeventcode:42


GET /_search 
{
  "query":
  {
     "term":{"cameoeventcode":102}
  }
  
}