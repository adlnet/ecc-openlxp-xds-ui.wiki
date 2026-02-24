## About
This is the UI for the OpenLXP: Experience Discovery Service. It allows you to create and manage your own experience collection, subscribe to other people's experience collections, and search for experiences indexed in the service.

Note: For this service to work properly you will need the XDS Backend component to accompany it.


## [XDS UI](https://github.com/adlnet/ecc-openlxp-xds-ui)

## Prerequisites
### Install Docker & docker-compose
#### Windows & MacOS
- Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop) (docker compose included)


#### Linux
You can download Docker Compose binaries from the
[release page](https://github.com/docker/compose/releases) on this repository.

Rename the relevant binary for your OS to `docker-compose` and copy it to `$HOME/.docker/cli-plugins`

Or copy it into one of these folders to install it system-wide:

* `/usr/local/lib/docker/cli-plugins` OR `/usr/local/libexec/docker/cli-plugins`
* `/usr/lib/docker/cli-plugins` OR `/usr/libexec/docker/cli-plugins`

(might require making the downloaded file executable with `chmod +x`)

### Installation

1. Clone the project

    ```terminal
    git clone https://github.com/adlnet/ecc-openlxp-xds-ui.git
    ```

2. Install yarn

    This project uses yarn as the package manager. If you already have yarn installed or are using a different package manager feel free to skip this step.

    > Start by installing yarn globally

    ```terminal
    npm install -g yarn
    ```

    > Verify yarn was installed

    ```terminal
    yarn -version
    ```

3. Install project dependencies

    > Installs all requirements for development

    ```terminal
    yarn
    ```

4. Run the project

    > Run the project in development mode

    ```terminal
    yarn dev
    ```

5. Run the project in production mode

    > Build the docker image

    ```terminal
    docker build -t openlxp-xds-ui .
    ```

    > Run the docker image

    ```terminal
    docker run -p 3000:3000 openlxp-xds-ui
    ```

### Configuration

All configuration settings for XDS UI can be edited within an `.env` file

The `.env` file can be found in the root directory of the project folder

> Example `.env` file

```js
// api gateway
NEXT_PUBLIC_BACKEND_HOST=
NEXT_PUBLIC_XAPI_LRS_ENDPOINT=
NEXT_PUBLIC_XAPI_LRS_KEY=
NEXT_PUBLIC_XAPI_LRS_SECRET=
```

**NEXT_PUBLIC_BACKEND_HOST**: The url for the XDS component

> Note: the lrs component is not required for the UI to function.

**NEXT_PUBLIC_XAPI_LRS_ENDPOINT**: The url for the LRS component

**NEXT_PUBLIC_XAPI_LRS_KEY**: The key for the LRS component

**NEXT_PUBLIC_XAPI_LRS_SECRET**: The secret for the LRS component


## Documentation

### Frontend Stack Documentation

[Next.js Documentation can be found here](https://nextjs.org/docs)

[React-Query Documentation can be found here](https://react-query.tanstack.com/overview)

[TailwindCSS Documentation can be found here](https://tailwindcss.com/docs/installation)

[Axios Documentation can be found here](https://axios-http.com/docs/intro)

[HeadlessUi Documentation can be found here](https://headlessui.dev/)

### Dev Tools Documentation

[Eslint Documentation can be found here](https://eslint.org/docs/user-guide/configuring)

[Prettier Documentation can be found here](https://prettier.io/docs/en/install.html)

[Jest Documentation can be found here](https://jestjs.io/docs/en/getting-started)
