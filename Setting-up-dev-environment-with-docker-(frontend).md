### Clone project

See [kengoson-web-client](https://github.com/kengoson/kengoson-web-client)


### Build docker image and substantiate container automatically

```
docker compose -f compose.dev.yml up -d
```

### Instructions for first time running

Run the following commands to enter the container we have built at previous step and generate necessary files if you haven't compiled it before.

First, enter the container:

```
docker compose -f compose.dev.yml exec frontend bash
```

Then run the following commands inside the container:

```
yarn install --frozen-lockfile
yarn prepare
yarn build
```

### Modify Dockerfile and rebuild docker image

In order to automatically run server in development mode whenever a container is created, you can change the CMD to `yarn dev` and rebuild the image.

Before:
```
CMD bash
```

After:
```
CMD yarn dev
```

--

Rebuild image with following command:
```
docker compose -f compose.dev.yml build --no-cache frontend
```

Once the image has been updated, you can restart the container with following commands and then start testing the functionality of your frontend.

```
docker compose -f compose.dev.yml down
docker compose -f compose.dev.yml up -d
```

### Footnote

If you are using the backend docker image and want to connect to it, change the NEXT_PUBLIC_API_HOST setting in .env/.env.local file to `http://localhost:backend_port` so that your frontend container can link to backend container.

port 80:
```
NEXT_PUBLIC_API_HOST=http://localhost
```

port 8080:
```
NEXT_PUBLIC_API_HOST=http://localhost:8080
```