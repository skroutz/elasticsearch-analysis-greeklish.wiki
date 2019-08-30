# A full example of a greeklish text pipeline

### Introduction

This token filter works by creating multiple forms of a single greek token.
i.e. from the single token `καλημερα` you can create greeklish forms like
`kalimera`, `kalhmera`, `kalimeres` (while, of course, also keeping the
original)
eg.
```
# Use the `_analyze` endpoint for analyzing some text
$ curl -X GET 'http://localhost:9200/test_greek_stuff/_analyze?pretty=true' -d '
{
  "text": "καλημερα",
  "tokenizer": "standard",
  "filter": ["greeklish"] },
}
'

{
  "tokens" : [
    {
      "token" : "καλημερα",
      "start_offset" : 0,
      "end_offset" : 8,
      "type" : "<ALPHANUM>",
      "position" : 0
    },
    {
      "token" : "kalimeres",
      "start_offset" : 0,
      "end_offset" : 8,
      "type" : "greeklish_word",
      "position" : 0
    },
    ....
    {
      "token" : "kalimera",
      "start_offset" : 0,
      "end_offset" : 8,
      "type" : "greeklish_word",
      "position" : 0
    },
    {
      "token" : "kalhmera",
      "start_offset" : 0,
      "end_offset" : 8,
      "type" : "greeklish_word",
      "position" : 0
    }
  ]
}

```
The intuition is that we will index all of those greeklish terms, and be able
to retreive our original token by searching for any of those.

**Notes:** 
  * This example uses ElasticSearch's
[`_analyze`](https://www.elastic.co/guide/en/elasticsearch/reference/5.4/indices-analyze.html)
endpoint, and assumes that there is an index named `test_greek` that includes a 
token filter called `greeklish` - see later)
 * This guide was compiled for ElasticSearch v5.x but should also be aplicable for
earlier versions. Later versions need minor adjustments.
A detailed pipeline for creating a document from a greek word and retreiving
it by searching for a greeklish one follows.


### 1. Create an Index with the proper analyzers
First of all we create an index, `test_greek_stuff`.  
This index will include 2 analyzers 1 for indexing and one for searching.  
Since the greeklish plugin expands the indexed terms by creating multiple 
greeklish forms, we will use this during index time to index the mutiple greek
forms.  
So by using such an analyzer we are creating an indexing greeklish (i.e. lating)
forms, when `PUT`ing a document in the index.  
Since we done that, we can just search for such greeklish terms. We don't need
a special token filter on query time to retreive such terms.  
For that reason, on query time, we will use another analyzer, that does not
include the `greeklish` token filter.  

The analyzer used for indexing is called `my_index_analyzer` and for searching
`my_search_analyzer`. On these analyzers we will also use a simple `lowercase` 
token filter and, also, a [Greek Stemmer](https://github.com/skroutz/elasticsearch-skroutz-greekstemmer)

```
$ curl -X PUT http://localhost:9200/test_greek_stuff -d '
{
  "settings":{
    "analysis":{
      "analyzer":{
        "my_index_analyzer":{
          "type":"custom",
            "tokenizer":"standard",
            "filter": ["lower_greek", "greeklish", "stem_greek"]
        },
        "my_search_analyzer":{
          "type":"custom",
            "tokenizer":"standard",
            "filter": ["lower_greek", "stem_greek"]
        }
      },
      "filter": {
        "lower_greek": { "type":"lowercase", "language": "greek" },
        "stem_greek": { "type":"skroutz_stem_greek" },
        "greeklish": { "type": "skroutz_greeklish", "max_expansions": 5 }
      }
    }
  }
}
'
```


#### Analyze some text with our analyzers

Since we have created our analyzers, we can use them to analyze some text.  


The index analyzer performs the greeklish terms expansion: 

```
$ curl -X GET http://localhost:9200/test_greek_stuff/_analyze\?pretty\=true -d '
{
  "text": "Καλημέρα",
  "analyzer": "my_index_analyzer"
}
'
{
  "tokens" : [
    {
      "token" : "καλημερ",
      "start_offset" : 0,
      "end_offset" : 8,
      "type" : "<ALPHANUM>",
      "position" : 0
    },
    {
      "token" : "kalimeres",
      "start_offset" : 0,
      "end_offset" : 8,
      "type" : "greeklish_word",
      "position" : 0
    },
    ...
    {
      "token" : "kalhmera",
      "start_offset" : 0,
      "end_offset" : 8,
      "type" : "greeklish_word",
      "position" : 0
    }
  ]
}

```

The search analyzer does not expand any terms.

```
$ curl -X GET http://localhost:9200/test_greek_stuff/_analyze\?pretty\=true -d '
{
  "text": "Καλημέρα",
  "analyzer": "my_search_analyzer"
}
'

{
  "tokens" : [
    {
      "token" : "καλημερ",
      "start_offset" : 0,
      "end_offset" : 8,
      "type" : "<ALPHANUM>",
      "position" : 0
    }
  ]
}
```


### 2. Add the Mappings for a text field

With the next command we are actually doing 2 things
 1. Creating a new type, `my_type`
 2. Creating a new field `my_field` that includes a mapping with custom index
    and search analyzers

We'll focus on the field and it's analysers, (Mapping types [are
depricated](https://www.elastic.co/guide/en/elasticsearch/reference/master/removal-of-types.html)
in later versions of elasticsearch anyway)

```
$ curl -X PUT http://localhost:9200/test_greek_stuff/_mapping/my_type -d '
{
  "properties": {
    "my_field": {
      "type": "text",
      "analyzer": "my_index_analyzer",
      "search_analyzer": "my_search_analyzer"
    }
  }
}
'
```

From now on, the `my_field` field of any documents indexed will be analyzed
using `my_index_analyzer`.  
Also, subsequent queries to that field will be analyzed with
`my_search_analyzer`.

### 3. Index documents

Let's `PUT` a document into our index

```
$ curl -X PUT http://localhost:9200/test_greek_stuff/my_type/1 -d '
{
  "my_field": "Καλημερα σε ολους"
}
'
```

### 4. Search documents using greeklish

We can now retrieves our index documents using greeklish (latin) queries.
```
$ curl -X GET http://localhost:9200/test_greek_stuff/_search\?pretty\=true -d '{
  "query": {
    "match": {
      "my_field": "kalimeres"
    }
  }
}
'

{
  "took" : 5,
    ....
  },
  "hits" : {
    "total" : 1,
    "max_score" : 1.2903798,
    "hits" : [
      {
        "_type" : "my_type",
        "_id" : "1",
        "_score" : 1.2903798,
        "_source" : {
          "my_field" : "Καλημερα σε ολους"
        }
      }
    ]
  }
}

```
