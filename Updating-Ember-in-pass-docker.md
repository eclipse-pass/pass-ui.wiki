Steps to update `ember` container in `pass-docker`. All steps take place in `pass-docker`:
1. ~~Pull all changes for `pass-ember`~~
2. Edit `.env` file to point to the right commit hash, seen in Github
3. Edit `docker-compose.yml`: change the tag name for the `ember` container
4. `docker-compose build ember` to build the thing
5. Get the image name: `docker images`
  `oapass/ember:201806015-96d1830`
6. Push image to Docker Hub now. `docker-compose push ember`
7. The image hash is reported when you push it to Docker Hub. If you aren't able to capture that information, you can get the repoDigest (the sha256 hash of the image)? `docker inspect --format='{{index .RepoDigests 0}}' $IMAGE`
8. Dump the hash into `docker-compose.yml`
`oapass/ember:201806015-96d1830@sha256:07f8fa7c42b379f35ce88857affa992496df6f2424cff91fdce9c2c364839f4d`