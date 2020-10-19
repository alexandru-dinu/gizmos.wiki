# Terminology

- **image** = set of layers
- **container** = instance of an **image**
- starting an image results in a running container (as many as you want, for the same image)

---

old

**clean-up /var/lib/docker/overlay**
```
docker system prune -a -f
```

**stop + remove containers**
```
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```