## `amazoncorretto:11-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:f0429ded9ce7e766bc1191352a15cba3eb16886a16ad30c497c26f9bb47f5769
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5aec2116910bf450a965ca699f40d5b4691544840032f9301884734ad25ac03b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.2 MB (211163521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55ea95ab125f66cb20356c5695e329e5a87849d7dc6ad9432152ffb15ae77c7f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:46 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:09:46 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 01:09:46 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3053bee32dcdb4cc95077a19b0b0d33d08ba41633fb45e788eaa46be49b47b9`  
		Last Modified: Fri, 04 Dec 2026 01:10:05 GMT  
		Size: 148.2 MB (148232910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6552ac629080730dcbef09be881086ecb7953ca8e977430973d26d678ec05452
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5553745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62f7c1c22dcb5d5c5a2f81c0fa8ff2bf28e48e04dd61553da5454af0f59e9e07`

```dockerfile
```

-	Layers:
	-	`sha256:6a28eb1e34479e238fbe9dd1900efab7011325bde887f1187aa3a1855cc524af`  
		Last Modified: Fri, 04 Dec 2026 01:10:02 GMT  
		Size: 5.5 MB (5542836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:238cc3d11f104c8fbddd4b2b993b4a2149858d1b7e3613b3450cc3355c17a686`  
		Last Modified: Fri, 04 Dec 2026 01:10:01 GMT  
		Size: 10.9 KB (10909 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:596005f66c38799831b7f66af39a26ec980a1b4a3f1d0124a8b48c63f3450529
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.2 MB (210163895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2a4060f3a6dacfd1641bfb62c704cf0f4fbbc0954ae4c5664842ef14f2e43e7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:28 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:09:28 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 01:09:28 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4f1d80b93936b7743c204a5d407c07dd90e61fc8adcf2fbc58b34b940373b07`  
		Last Modified: Fri, 04 Dec 2026 01:09:47 GMT  
		Size: 145.4 MB (145387242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:02e66b3cff10d427a6650f24dcdd611bb33b1e7012d21dd9f7444cb7f13171ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5553367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74442e4b62945eb0f4642a586954badb9dda06bc9216355b08976b9eb71c3738`

```dockerfile
```

-	Layers:
	-	`sha256:ed609cffc98ab252774ec1a47c453125fb231aaba016779047800b3e3ecd3f26`  
		Last Modified: Fri, 04 Dec 2026 01:09:45 GMT  
		Size: 5.5 MB (5542318 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ccd20410095a2a44745c7f02615db128e1f660c080c65c1ad7b7e3c95d5e7db`  
		Last Modified: Fri, 04 Dec 2026 01:09:44 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
