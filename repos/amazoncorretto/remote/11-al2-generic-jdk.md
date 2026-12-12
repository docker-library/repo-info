## `amazoncorretto:11-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:5bb0c140a80d9065d1681f558562f7cbff623aba5425a3eca3330999672825f9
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
$ docker pull amazoncorretto@sha256:05fcf2982e92bb98f592aa74f0115558ea6828ab1036a8e694c1f1a25088c0e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.2 MB (210219738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb775d4e5c8c1a5f94e3d7fff33ed4d695159859d584dfb588b7be369c62b8b8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:34 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:34 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 12 Dec 2026 00:09:34 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:003f64e580579c6e5785403574333541a130efef42dc7cd523fdd5175b36f8fb`  
		Last Modified: Sat, 12 Dec 2026 00:09:54 GMT  
		Size: 145.4 MB (145420277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d75a7337e938476cc947dce91ce41809644f6a1261f112c5aa1a97b8dcfe0384
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5553368 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4e4c791739b4169d509e35979dcf0dce35f84ba21fe73dc7b7025d8038c858f`

```dockerfile
```

-	Layers:
	-	`sha256:bbf3ce6110bbe671d433a8d3d895ecd73a5c6935d75405f4a4c0d022aa3d7139`  
		Last Modified: Sat, 12 Dec 2026 00:09:51 GMT  
		Size: 5.5 MB (5542318 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3be18eed2ab665002d30cb28a0f31980574083a03d6f3f05db50f3365d1804e1`  
		Last Modified: Sat, 12 Dec 2026 00:09:51 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
