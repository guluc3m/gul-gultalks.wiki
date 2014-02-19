These are some examples of the REST use for the application (using 0.0.0.0:3000 as the example).
*NOTE*: This code is a draft, so there surely is a better way to do these things.

## Obtaining a list of talks

request: GET

http headers: application/json

destination url: http://0.0.0.0:3000

*returns:* complete list of talks that appear in the index page and all their attributes (in JSON format)

## Obtaining the data of a single talk

request: GET

http headers: application/json

destination url: http://0.0.0.0:3000/talks/9

*returns:* information of the talk 9

NOTE: Need to figure how to implement this better

## Adding a new talk

request: POST

http headers: application/json

arguments:

```
talk[title]	Test Talk	
talk[brief_description]	Brief description	
talk[description]	This is a long description	
talk[speaker]	Speaker name	
talk[speaker_contact_info]	mail@mail.mail	
talk[comments]	No comments	
talk[tags]	No tags	
talk[content_url]	http://url	
talk[level]	3
```

*returns:* data of the new talk added to the database:

```
{"id":14,"title":"Test Talk","brief_description":"Brief description","description":"This is a long description","speaker":"Speaker name","room":null,"date":null,"start_time":null,"end_time":null,"assisted_by":null,"speaker_contact_info":"mail@mail.mail","votes":null,"comments":"No comments","level":3,"tags":"No tags","content_url":"http://url","active":null,"created_at":"2014-02-19T16:44:23.719Z","updated_at":"2014-02-19T16:44:23.719Z","conference_id":null}
```