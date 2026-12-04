## `amazoncorretto:11-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:c80cd28f473ae4c6f5aebf292df292e09cf158d2f1f49548995fdca568545e1c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:6f6c1ec1f0d4ab7afaf4c58c76bcbb11888b1295ee28ce62a81c809947f1330a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.2 MB (211163600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd68f847e50ded107dc61075f86d19567522f2a7e3495d7faa5cfb92a269cbf0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:19 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:19 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:35 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:35 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 03:09:35 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72bf0aba2d420c5487a9e89071150c078e6e8f39513585a2e2c41d534c07fea3`  
		Last Modified: Fri, 04 Dec 2026 03:09:53 GMT  
		Size: 148.2 MB (148232989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:11b7920067395b1e6eacc0c6e63e486e494cc1f555a4462eeaaeadc87df94bde
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5553746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e465f145e397968b01e9e3256cb6936b1eff6d3f5295b1f90084a79bcb48c3b2`

```dockerfile
```

-	Layers:
	-	`sha256:81b7c39608068974beb9e1065555abb2dce23af95bdeb26aacc33c4b16a9a6cf`  
		Last Modified: Fri, 04 Dec 2026 03:09:50 GMT  
		Size: 5.5 MB (5542836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06b62412fcbcec97039e85d556ae1bc5fbffd4584e569847b4e39317c26ba770`  
		Last Modified: Fri, 04 Dec 2026 03:09:50 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:4bc239c8f84c831f62c86a0e54010c008d8a7a00fd5b6bec2aed473c1e21927c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.2 MB (210163864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9502d9794768230af795ed0face02584bd2f6c61318e3bc40508dd9e225d9476`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:56 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:34 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:34 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 03:09:34 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7b32d8e0d0519e1fe2a158c800bfc9488fff85983adf72f49e2d7a93997367`  
		Last Modified: Fri, 04 Dec 2026 03:09:54 GMT  
		Size: 145.4 MB (145387211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9a44761a3fae4d9ec474f5a73297441c3887b17a26229dd2daa1088478497b0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5553368 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8146e5e95ea7a038e17561264db51e880bfabdce2246f99e882a51f6bc37f00`

```dockerfile
```

-	Layers:
	-	`sha256:4c2197a7cc241344a33bff38029e0b1ccde14d70ed21b8a9b03f10165d7a944a`  
		Last Modified: Fri, 04 Dec 2026 03:09:51 GMT  
		Size: 5.5 MB (5542318 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb4bc3ec286bda42b8585d24411651da47cb1276060f92b13d610e4237fbdcac`  
		Last Modified: Fri, 04 Dec 2026 03:09:51 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
