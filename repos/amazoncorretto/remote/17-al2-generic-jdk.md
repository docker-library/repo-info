## `amazoncorretto:17-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:96e619a0e106b0c5055213b7c379bffc0b7818bb4d54388a9c11b91a440fc86a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:d2dc7b1963682942ca6b4f6e7458bdae5cd930e54e5dc9bc2ffc537f28338c7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.7 MB (215726355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6742df8958cb6b2c1d9481df0aa3e14d81128b2ea8b3030df6c62564fd6cc4fc`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:34 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:34 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 09 Dec 2026 22:10:34 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:356b331db202f13074b3986a4700d727c197d6077bee947ecffdee94a3518e59`  
		Last Modified: Wed, 09 Dec 2026 22:10:53 GMT  
		Size: 152.8 MB (152787801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:be82197d6a63dd823af21130336b83fd7e75a24e2b1ec07b30230965434439f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5547253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4c25cb8b2d8341eb0b4cb20285ab4b2175b141da89839c1273d517cb4e2b02d`

```dockerfile
```

-	Layers:
	-	`sha256:db24483eeefca6b4af0f56c83e4c1a8ced7dea865ec2459add956e8e033d3bc8`  
		Last Modified: Wed, 09 Dec 2026 22:10:50 GMT  
		Size: 5.5 MB (5536343 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:584dbdd9b1c6240a0b126c450d2cf1bc84a9875b6adcf06a847eb2a1274c3484`  
		Last Modified: Wed, 09 Dec 2026 22:10:50 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:695d01522859608ed986f6f27c7b08ea023169b31a2fe9c67261317f234f0b8e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.3 MB (216320628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d648be755149469eebaa4f258260f76fb6d26f858279764af62ea8038efebe7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:20 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:20 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 09 Dec 2026 22:10:20 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3211b4c8cd25276cc5b9ed9985e0003582079578d9ff103282e914dae952efcc`  
		Last Modified: Wed, 09 Dec 2026 22:10:41 GMT  
		Size: 151.5 MB (151533148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b287122f89ab156ceecc791cf1ae30de05bb0b1eb6b9d9f0fdc07a56732aefba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5546069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af72606f40358658bc57f964588af44ffdb6aa68eb0cddc9f75d99b5d89cd6e2`

```dockerfile
```

-	Layers:
	-	`sha256:1339cd15c14152b72d0175aa495a54645cc4e62a61d05674c8bc63891b3fe6c3`  
		Last Modified: Wed, 09 Dec 2026 22:10:37 GMT  
		Size: 5.5 MB (5535020 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a94058fa875b2e8031210323a76ebc3ce0c211c309d9f85ba1f6c50dedda0767`  
		Last Modified: Wed, 09 Dec 2026 22:10:37 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
