## `amazoncorretto:11-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:408e7ccd7bcc0c4261e9116566379d5eed662302c4b0c0ae0baf6885f518095a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:4b6913d257c053d6a25cc216377a84d40dc909527ce78e878e50d24b1af89f78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.2 MB (211177573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11e7c695912fd4a9d08ebfb734942eaebb23ee7e9316d6a17ae9abd659d7ff5c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:11 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:11 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Thu, 17 Dec 2026 22:10:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4689e7911793037e8365220a5849a22c8dfe344e056087b186e2d20a88764cf1`  
		Last Modified: Thu, 17 Dec 2026 22:11:02 GMT  
		Size: 148.2 MB (148242459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0008baf54284eb84e40e0c041288757bbd42eb18b7d50d229dbb88ea70e8207e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5589094 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:040d21471e73bcf9c15ad5afb61359c6ae312144c8b8eb8cff8584fdbf22690b`

```dockerfile
```

-	Layers:
	-	`sha256:34cb7b042a8c1bd5c66b979b0c4c897d69c6b24b1b00614d0669ac9fb9bbcefb`  
		Last Modified: Thu, 17 Dec 2026 22:10:59 GMT  
		Size: 5.6 MB (5578184 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f46336add440cc4eef77a60222bc78213b2c66c66587f015e944b3288578cd9e`  
		Last Modified: Thu, 17 Dec 2026 22:10:59 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:8da58cf5bb497b67f4346809ed77b4bb52c9e67d7787d06583feb6876a7221c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.2 MB (210210797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0f1f48d117eb4a15b8b2fe37a0d5fa37378bdfbc67a539f454dba0e0d653500`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:00 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:00 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Thu, 17 Dec 2026 22:10:00 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2166ae0ab4afc53a44a1980f2efe55ecf5192e09313322240d44409c602b0ba`  
		Last Modified: Thu, 17 Dec 2026 22:11:03 GMT  
		Size: 145.4 MB (145416213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6478e667908592a965c54318886e6484d7b9ac2422f5c456fea5f8bfbc93e3a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5588716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15dbfe216331ffd07dca57d8d13c87c9ce0aaa735f0449fbbc72b6fc132b0e5e`

```dockerfile
```

-	Layers:
	-	`sha256:57dc2ffda9f25d0c401d2badc8f0e2eb54ca977ef8c537cc78e207e6f028c2fe`  
		Last Modified: Thu, 17 Dec 2026 22:11:00 GMT  
		Size: 5.6 MB (5577666 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f4d77b1fa78b9edd5fd7e51d061e15b8ec6fc5dcb7d2e40a7349e65b8be38b2`  
		Last Modified: Thu, 17 Dec 2026 22:11:00 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
