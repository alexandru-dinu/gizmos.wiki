# Terminology

- **image** = set of layers
- **container** = instance of an **image**
- starting an image results in a running container (as many as you want, for the same image)

# Commands

## Containers

```bash
# to see all containers, including those not running
docker ps -a  

# remove container <id>
docker rm <id>

# remove all containers
docker ps -q -a | xargs docker rm
```

## Images

```bash
# list all images
docker images

# delete image <id>
docker rmi <id>
```

---

**clean-up `/var/lib/docker/overlay`**
```
docker system prune -a -f
```

**stop + remove containers**
```
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```