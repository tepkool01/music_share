Use Node.js 22 or 24 with Yarn Classic 1.22.22. The development image uses Node.js 24.

## Running
1. `yarn install --frozen-lockfile`
2. `yarn run serve`
3. Run `yarn run build` to check the production bundle.

The Vue CLI build plugins and development server still request older serializer and middleware versions. Yarn warns about their pinned replacements. Keep these pins scoped to the three listed parents. When upgrading those parents, check the production build, static files, audio seeking and hot reload before removing the pins.

## Adding new package
- yarn add package_name
- yarn add package_name --dev

---
## Docker Compose
- docker-compose up
- docker-compose up --build
## Docker
- Building an image `docker build -f client/Dockerfile.dev -t TAG_NAME ./client` from the repository root
- Running an individual docker container `docker run -p 8080:8080 IMAGE_NAME`
- Getting a shell into the existing running docker `docker exec -it CONTAINER_ID sh`
- Getting an isolated shell `docker run -it IMAGE NAME /bin/sh` (this creates a new, isolated environment based on the image, it will not affect the currently run container)