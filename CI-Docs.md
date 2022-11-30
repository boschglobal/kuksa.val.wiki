Some information how current CI is structured.

For performance critical tasks, self-hosted runners are used (as the GH ones sometimes are slow, and thus time out after 6h). Potentially with self-hosted runners, more jobs can run in parallel.

The main goal is, that the runners do not need much special configuration, they just require buildx enabled docker.

For performance reasons some runners will have  buildx contexts configured in such a way that builds will be delegated to a native platform (see https://www.docker.com/blog/speed-up-building-with-docker-buildx-and-graviton2-ec2/ for the pattern).


# Current setup in eclipse/kuksa.val.feeders

There is one runner of type "self-hosted" this is an ubuntu VM "kuksafeederrunner" (IDE zone 5, vm on Epyc Gen 1) machine the buildx context for the gh action runner looks like this
```
NAME/NODE DRIVER/ENDPOINT                                    STATUS  PLATFORMS
local *   docker-container                                           
  local0  unix:///var/run/docker.sock                        running linux/amd64*, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
  local1  ssh://xxx@kuksaactionrunnerarm64.xxx running linux/arm64*, linux/arm/v7, linux/arm/v6
default   docker                                                     
  default default                                            running linux/amd64, linux/386, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/arm/v7, linux/arm/v6
```

Thus amd64 builds are done locally and arm64 builds automatically dispatched to kuksaactionrunnerarm64 (IDE zone 5, Pi4)


