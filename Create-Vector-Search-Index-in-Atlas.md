Currently, Farspeak uses MongoDB Atlas to store and process data. Also at the moment of this writing, the data is not encrypted at rest, therefore it is strongly recommended to use your own database to work with Farspeak.

To use your own database with Farspeak you will need to set it up in your Atlas account.

To do this please follow the following steps:

In the Atlas dashboard please go to "Atlas Search" tab and click on "Create Search Index" button:

<img width="1230" alt="image" src="https://github.com/farspeak/farspeak-js/assets/170480/25216551-ce87-4272-9475-8bb96b1a5908">


Select JSON Editor and click next:

<img width="1000" alt="image" src="https://github.com/farspeak/farspeak-js/assets/170480/af5bcc79-b2c1-4017-b75f-aa163ece48f0">


1. Select your `entities` collection you created before in your database.
1. Enter your vector name. Please pass this name as an argument to the Farspeak instance as `vectorIndexName`.
1. Copy and paste the JSON definition from below.

<img width="983" alt="image" src="https://github.com/farspeak/farspeak-js/assets/170480/d7443ef6-92ff-456d-a3b0-46718c040ae7">


Vector definition needs to equal to this JSON:

```json
{
  "fields": [
    {
      "numDimensions": 1536,
      "path": "embedding",
      "similarity": "cosine",
      "type": "vector"
    },
    {
      "path": "type",
      "type": "filter"
    },
    {
      "path": "model",
      "type": "filter"
    }
  ]
}
```

Finally, click on Create Search Index on the next page and wait for index to be created, it takes couple of seconds.

That's it! You're now ready to make RAG apps with Farspeak using your own database.

NB: If you have problems connecting to your database, make sure it's accessible from anywhere:

Go to "Network Access" in the sidebar and click on "Add IP Address":

<img width="1401" alt="image" src="https://github.com/farspeak/farspeak-js/assets/170480/32b6dbc2-7cfb-4952-bd47-b6ab51e3caff">

And then select to add access from anywhere and save the settings.




