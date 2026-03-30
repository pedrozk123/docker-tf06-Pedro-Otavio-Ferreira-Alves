docker-compose up -d:

WARN[0000] /home/administrador/lab_compose_tf06/docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
[+] Building 4.7s (8/8) FINISHED
 => [internal] load local bake definitions                                                                                                                         0.0s
 => => reading from stdin 543B                                                                                                                                     0.0s
 => [internal] load build definition from dockerfile                                                                                                               0.1s
 => => transferring dockerfile: 147B                                                                                                                               0.0s
 => [internal] load metadata for docker.io/library/nginx:alpine                                                                                                    1.4s
 => [internal] load .dockerignore                                                                                                                                  0.1s
 => => transferring context: 2B                                                                                                                                    0.0s
 => CACHED [1/2] FROM docker.io/library/nginx:alpine@sha256:e7257f1ef28ba17cf7c248cb8ccf6f0c6e0228ab9c315c152f9c203cd34cf6d1                                       0.1s
 => => resolve docker.io/library/nginx:alpine@sha256:e7257f1ef28ba17cf7c248cb8ccf6f0c6e0228ab9c315c152f9c203cd34cf6d1                                              0.0s
 => [2/2] RUN apk add --no-cache iputils                                                                                                                           1.9s
 => exporting to image                                                                                                                                             0.6s
 => => exporting layers                                                                                                                                            0.2s
 => => exporting manifest sha256:d7cce4b37eaa2957cd92efc93d42cfe53daf10fee2dd15aef37abd38ab4463ca                                                                  0.0s
 => => exporting config sha256:1995187e93e54c88360b0babf27e8010a7185d5644e607f25b0b1a65219335a0                                                                    0.0s
 => => exporting attestation manifest sha256:460c61d2f33118315de67be252ca25b4942c89455cac4a61ea46951478d6a598                                                      0.1s
 => => exporting manifest list sha256:0ad303514568d4f193ef2828948f307823747334ef0c13fe06de47eef1267f98                                                             0.0s
 => => naming to docker.io/library/lab_compose_tf06-web:latest                                                                                                     0.0s
 => => unpacking to docker.io/library/lab_compose_tf06-web:latest                                                                                                  0.1s
 => resolving provenance for metadata file                                                                                                                         0.0s
[+] Running 5/5

-----------------------------------------------------------------

docker-compose ps:

 ✔ Container lab_compose_tf06-cache-1  Running                                                                                                                     0.0s
 ✔ Container lab_compose_tf06-web-1    Running                                                                                                                     0.0s
Attaching to cache-1, web-1IMAGE                  COMMAND                  SERVICE   CREATED          STATUS          PORTS

-----------------------------------------------------------------

Um teste de conectividade (ping) entre os contêineres:

WARN[0000] /home/administrador/lab_compose_tf06/docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
PING cache (172.19.0.2) 56(84) bytes of data.
64 bytes from lab_compose_tf06-cache-1.lab_compose_tf06_default (172.19.0.2): icmp_seq=1 ttl=64 time=3.55 ms
64 bytes from lab_compose_tf06-cache-1.lab_compose_tf06_default (172.19.0.2): icmp_seq=2 ttl=64 time=0.188 ms
64 bytes from lab_compose_tf06-cache-1.lab_compose_tf06_default (172.19.0.2): icmp_seq=3 ttl=64 time=0.200 ms
64 bytes from lab_compose_tf06-cache-1.lab_compose_tf06_default (172.19.0.2): icmp_seq=4 ttl=64 time=0.166 ms