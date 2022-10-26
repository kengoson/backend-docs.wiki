### Clone project

See [kengoson-backend](https://github.com/kengoson/kengoson-backend)


### Change volume setting in compose.dev.yml to your corresponding directory if needed

```
volumes:
    - ./:/code/
```

Everything should be mounted/put into /code/ directory inside container.

You can use `ls -la` in docker container to see if the files have been put into that directory.


### Launch application with docker compose
```
docker compose -f compose.dev.yml --env-file .env up -d
```

That's it!