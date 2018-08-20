The author mode is an advanced developer mode that allows developers full access to the functionalities of the API.
The query and response body format is same as the original API for that social media platform provides, with minor differences.

## Querying in Author Mode

**The HTTP post link is:**
```
localhost:<portno>/search      //Default portno is 4000
```
**The POST body format is:**

JSON body
```
{
   "smpList": [
      { "name":"", "params":{ ... } },
      { "name":"", "params":{ ... } },
      { ... }
  ]
}
```

**Description:**

* **smpList:** The smpList attribute is an array containing the list of social media platforms to fetch data from.

* **name:** The name tag contains the name of the social media platform(SMP). Valid names are: youtube, twitter,
        googleplus, dailymotion, vimeo, flickr and tumblr. Note the names are case sensitive.

* **params:** The params tag contains the parameters of that particular SMP. Each SMP has its own body format. 
          Please refer to its documentation for their body format.

Sample Query:
```
{
   "smpList": [ 	
      {
         "name": "youtube",
         "params":{
            "part": "id, snippet",
            "query":"imran khan"
         }
      },
      {
         "name": "twitter",
         "params":{
            "q": "Imran khan"
         }
      },
      {
         "name": "flickr",
         "params": {
            "text":"imran khan"
       }
   ]
}
```