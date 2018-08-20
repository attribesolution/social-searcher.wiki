The consumer mode is a simple mode designed with simplicity and ease of use in mind. It provides a pre-defined format to query from each social media platform(SMP) and returns the result in a common format.

## Querying in Consumer Mode

**The HTTP post link is:**
```
localhost:<portno>/socialsearch      //Default portno is 4000
```
**The POST body format is:**

JSON body
```
{
   "smpList": [ smp_names ]
   "params":{ "query":"",
              "maxResults":x
              "sort": sort_values 
            } 
}
```

**Description:**

* **smpList:**_(Required)_ The smpList attribute is an array containing the name of social media platforms to fetch 
                           data from. Valid names are: youtube, twitter, googleplus, dailymotion, vimeo, flickr & 
                           tumblr. Note the names are case sensitive.

* **params:**_(Required)_ The params object contains common parameters to be queried from all social media platforms.
    + **query:**_(Required)_ The keyword to search against.
    + **maxResults:**_(Optional)_ The total number of results that should be returned.
    + **sort:**_(Optional)_ The filter based on which results are reordered or fetched.
                          Acceptable values are "relevance", "rating", "recency", "title", "views". 

**Sample Query:**
```
{
	"smpList": [ "dailymotion", "twitter", "flickr", "youtube", "vimeo", "googleplus", "tumblr"],
	"params": {
		"query":"Computer Science",
		"maxResults":10
                "sort":"views"
		}		
}
```

**Response Body:**
```

{
    query:(The value of your query),

    resultList:[ {name: (name of the SMP)
                   results:[{ title:"", user:"" , url:"", views:"", likes:"", desc:"", time:"" }, ... ] },

                 { name:""
                   results:[{ title:"", user:"" , url:"", views:"", likes:"", desc:"", time:"" }, ... ] },

                 { ... }
               ]
}

```

**Note:** Based on the result of the SMP, if it has embed tags or any extra parametes they will show up in the embed or extras tag.