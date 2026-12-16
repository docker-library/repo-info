## `amazoncorretto:8u514-al2-generic`

```console
$ docker pull amazoncorretto@sha256:865f12943df6ad356633e83b0961b893f6b10d32b492d2d134d702645e788272
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-generic` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:9745bb8b5257cce1b713e0257caf35b9b9b8e4f30e71ce2e2fd9f5a48c02301c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (122995948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f266a15ec053d618fa658396a46b0b8379d5769ae59446b9425706db6437f6b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:55 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:55 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:17:49 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:17:49 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 16 Dec 2026 03:17:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:17:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1501dcf3e391c6110c22ba7a3e27874237a2492dddbb98877a2f6c2ddec706ee`  
		Last Modified: Wed, 16 Dec 2026 03:18:30 GMT  
		Size: 60.1 MB (60056279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-generic` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3578691fe7376c829f0fc06469dbcd7b7342a0ba0479c036e41438c97682d0d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412665 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be82e7bbfc818486700b8c756785e54290cc19c288305bbe87c60f3fbdd4dbc8`

```dockerfile
```

-	Layers:
	-	`sha256:19974f98800fe45da458f862dc442c35371575801094cdc6aac80bea168a2c23`  
		Last Modified: Wed, 16 Dec 2026 03:18:28 GMT  
		Size: 5.4 MB (5401756 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a22680885bb6f312b6b2fb70edfebe2b3f7748780140fe7de3a2ca63ea1c6abf`  
		Last Modified: Wed, 16 Dec 2026 03:18:27 GMT  
		Size: 10.9 KB (10909 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-generic` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:05a81b6be916032e281e6ad2f2db41d0005945d2bebca722560101f2957372b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.7 MB (124726312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efe724e20593e03d8a15cd464abe256b826ecbed0c209e455dcef7ab93fc0b0e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:40 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:40 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:48:59 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:48:59 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 16 Dec 2026 03:48:59 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:48:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c712aa1d89d5e56513c788b046f2be722e43029bdfe6ef51afd56702b6c0b9b`  
		Last Modified: Wed, 16 Dec 2026 03:49:43 GMT  
		Size: 59.9 MB (59926851 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-generic` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a75d3bc2341ffa0dee9a6d2d3753c6d63b7763609324fd461f3f40263025397a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f46b7bf38208d445d2ccaa243374a4b407ab5b4a448c3ed8e4812eefb0962d7e`

```dockerfile
```

-	Layers:
	-	`sha256:da32774ca778cfd261561b2984a7dbddb428b4ff971ba171d57d9562afba94b7`  
		Last Modified: Wed, 16 Dec 2026 03:49:41 GMT  
		Size: 5.4 MB (5401318 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fd1a1d38b20d30be89f478cf2a863aaee75201e7415159b61128054c83756a6a`  
		Last Modified: Wed, 16 Dec 2026 03:49:41 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
