## `amazoncorretto:8-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:857f22dea263bfa6937d5cf9af61d9cfe2587355474e5e616bd89ca5efca0b74
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:1c60ae5815cb530884616f7704ef90d2923e87972a62fff32eb0fd4024f8720b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (122989022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecf113ee4c38f663a3f72c1ac27bb0fa0679e678aba1b4860606f624ee02e7d2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:02 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:02 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Thu, 17 Dec 2026 22:09:02 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4c11129b0caabbdb8362ea1cb5524a87f035200581c72ce3a62e73bd1f856bc`  
		Last Modified: Thu, 17 Dec 2026 22:09:43 GMT  
		Size: 60.1 MB (60053908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a7e3aac39d627a5034ac0193eda87367117334eed52b6ee0b0de2a15da6cf6e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:524e044860332788d8c29fba81b22597c9faa3ebfa7b559fc4d50ee65b53fb6f`

```dockerfile
```

-	Layers:
	-	`sha256:4c80e749c6cd5f37e9bf97e1299a464c724e6afb046584d1f267ed1d306cce0c`  
		Last Modified: Thu, 17 Dec 2026 22:09:42 GMT  
		Size: 5.4 MB (5401758 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68755fc6ba4be27f37c09b06fcaa12eb18cef7ca2b93fc24a33ede4bf0e29bbf`  
		Last Modified: Thu, 17 Dec 2026 22:09:41 GMT  
		Size: 10.9 KB (10909 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:e0559c7a685597c0f45f4cf6146012912a336561f5b1b0d0f6fd466156701bc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.7 MB (124720509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e6ff4f6ad5938f0a79b4ba730963f6a178748d2aef45ff542ac4e55df84069e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:08:41 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:08:41 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Thu, 17 Dec 2026 22:08:41 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:08:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0195c50ffdb9d6542e5feb5f3624876b5597576d75293b3386a54aa1483a729f`  
		Last Modified: Thu, 17 Dec 2026 22:09:22 GMT  
		Size: 59.9 MB (59925925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3ca6d64d2aa47bf0b62469e6c489e9d75683a719e2a2fceb0da12bea7db2c942
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412369 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db394a097e7f0ff9859b164c2183c761170552d8a15e478bcecba064afb9dd00`

```dockerfile
```

-	Layers:
	-	`sha256:b70d5fbe1ab364a9e84b8fc0bf9445cdc1515951e8e4208ed6134f34baddc457`  
		Last Modified: Thu, 17 Dec 2026 22:09:20 GMT  
		Size: 5.4 MB (5401320 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:720c5064cf4a774a8de2541d0fb79d34e86656902cc8449bb9976a9777f9c355`  
		Last Modified: Thu, 17 Dec 2026 22:09:19 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
