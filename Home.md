Welcome to the cherrypy-app wiki!

- JSON | XML
- How to support variety of clients mobile | laptop | watches

RESTful
```
http://localhost:8080/nirvana/
http://localhost:8080/nirvana/albums/nevermind/
```
vs querystring URI conversion and handling
```
http://localhost:8080/?artist=nirvana
http://localhost:8080/albums/?artist=nirvana&title=nevermind
```

## CMDs

```
curl -X GET -H "Accept:application/json" http://0.0.0.0:8080 | python -m json.tool
vimdiff <(curl -X GET -i http://0.0.0.0:8080) <(curl -X GET -i -H "Accept:application/json" http://0.0.0.0:8080)
```


### DEPLOY
https://stackoverflow.com/questions/1463510/deploying-cherrypy-daemon