Welcome to the cherrypy-app wiki!

- JSON | XML
- How to support variety of clients mobile | laptop | watches
- Resource location querystring | URI path

## CMDs

```
curl -X GET -H "Accept:application/json" http://0.0.0.0:8080 | python -m json.tool
vimdiff <(curl -X GET -i http://0.0.0.0:8080) <(curl -X GET -i -H "Accept:application/json" http://0.0.0.0:8080)
```