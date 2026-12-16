## `amazoncorretto:11-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:8b808f6e54777f8bd0a7e225eba4080ce9e2750b7b094cdc88f10ebc7fbefdd4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:19116cd59f54d3934489641a50815a52c7944332fa21afe30a41ff4c7c0d6ca2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.2 MB (211186869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7018ef5ebd9e702f24a88603a0c29fb6d20cfa614fba5d087600be4dd1ef56aa`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:08:47 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:08:47 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 12 Dec 2026 00:08:47 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:08:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9df98271c4f6e9eae734e67e6547f30e22ca5489cfc69412e4ad4e3bdfc61951`  
		Last Modified: Sat, 12 Dec 2026 00:09:08 GMT  
		Size: 148.2 MB (148247200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:79873118403661d81859ca3326d6d4001e49fc06db33fa0007c99045c4431426
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5553746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66967b5ab9df548e88a6c4771bd1a5e881e997d033966c6dc46b664f983a5a45`

```dockerfile
```

-	Layers:
	-	`sha256:37e1bad77450d8a52b6c5ae305df9b2a1c58e2c425abe5a4dd0db0de3f0caa61`  
		Last Modified: Sat, 12 Dec 2026 00:09:04 GMT  
		Size: 5.5 MB (5542836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89d39496fda00144f92f4c9919ad7d9ec6bee4481ef5ed60ecb43b2e29082f43`  
		Last Modified: Sat, 12 Dec 2026 00:09:04 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:4f7703bde6cf3abc128bf03c278accaabc2cb5d6295ef54d649026aff84249ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.2 MB (210219790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:825077b645aad60525c01f3ed0e7cf6c0e4acaeb2b87abb4c9aa44cfd2868d50`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:40 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:40 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:49:50 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:49:50 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 16 Dec 2026 03:49:50 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:49:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:378e2ba8bc3b961ea232c03e89b84c20471fde5e8943dfdff0b4ec1e3567d981`  
		Last Modified: Wed, 16 Dec 2026 03:51:09 GMT  
		Size: 145.4 MB (145420329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:76a5bf22a2115af3cb0f85e29f0f8bbc98d76c44c57f7ad2776a47de4c157189
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5588713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea1972db9911474ff44171d53a79403795fe2a9e05ae60f343ed0d1db66162d5`

```dockerfile
```

-	Layers:
	-	`sha256:9d8f79677e9e2e80d8569e68f7d137cd4696bf96890e7712e96a37321f897c2d`  
		Last Modified: Wed, 16 Dec 2026 03:51:07 GMT  
		Size: 5.6 MB (5577664 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f507581ed01f4bd37a562e931489bc3f5dec3056c0cc23f80c62d18023258ccb`  
		Last Modified: Wed, 16 Dec 2026 03:51:06 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
