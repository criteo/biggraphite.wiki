```
POST _analyze
{
      "tokenizer": {
          "type": "path_hierarchy",
          "delimiter": "."
      },
  "text": "one.two.three"
}

DELETE cchary_test

PUT /cchary_test
{
  "settings": {
    "analysis": {
      "analyzer": {
        "path-analyzer": {
          "type": "custom",
          "tokenizer": "path-tokenizer"
        }
      },
      "tokenizer": {
        "path-tokenizer": {
          "type": "path_hierarchy",
          "delimiter": "."
        }
      }
    }
  },
  "mappings": {
    "_doc": {
      "dynamic": "true",
      "properties": {
        "path": {
          "type": "keyword",
          "fields": {
            "tree": {
              "type": "text",
              "analyzer": "path-analyzer",
               "fielddata": true
            }
          }
        }
      }
    }
  }
}
  

GET cchary_test

GET cchary_test/_doc/1

GET cchary_test/_search
{
  "query": {
    "bool": {
      "filter" : {
        "term" : {
          "path.tree": "one"
        }
      }
    }
  }
}

GET cchary_test/_search
{
   "size": 0,
   "aggs": {
      "paths": {
         "terms": {
            "field": "path.tree"
         }
      }
   }
}

PUT /cchary_test/_doc/1
{
  "name": "test",
  "path": "one.two.three.four.five"
}

POST cchary_test/_analyze
{
  "analyzer": "my_analyzer",
  "text": "one.two.three.four.five"
}
```