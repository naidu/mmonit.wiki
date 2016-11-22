Welcome to the docker-mmonit wiki!

After you have pulled the Dockerfile, you can build the image using

`docker run .`

At the end of successful build, it will create an image. You can use this image to launch your mmonit container. To do so, use the bellow command.

`docker run -dit -p 2812:2812 -p 8080:8080 --name mmonit <image_id> start`

At this point your mmonit container is up and running.  Go to page `http://<container_ip>:8080` to open the web interface. 
