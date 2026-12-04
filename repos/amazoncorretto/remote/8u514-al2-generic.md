## `amazoncorretto:8u514-al2-generic`

```console
$ docker pull amazoncorretto@sha256:304036d8d6a59dde6874e92f464afbc06fd9115e798dd3df362fa62a7fb4337a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-generic` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:6adeadcde74efb1bfe1afc8e762d8bcc222deb32d4ffb68f4e55708f3e738548
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (122957601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d2332e843bb647df81c7536ee0f324473269ef143d683056fa520523976a4c8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:19 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:19 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:08:39 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 03:08:39 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 03:08:39 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:08:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad855665653d5b4fa1200dc1e45dc526d8d108f5f21e66bb6c8e3007d0e6de8f`  
		Last Modified: Fri, 04 Dec 2026 03:08:54 GMT  
		Size: 60.0 MB (60026990 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-generic` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e63f0bc287f4178c579f87116251d5a1ac4f924f8e8edc6b027a7ec6c9ce9867
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5366685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13efd4719d653cb8a14331e5eebc2e391ab7c4e1ba2f846277e907183bf827f0`

```dockerfile
```

-	Layers:
	-	`sha256:738e38a7cb8d017795eff0888423e47f2b3ef525c0c5cffc5612b84cb7c7a095`  
		Last Modified: Fri, 04 Dec 2026 03:08:53 GMT  
		Size: 5.4 MB (5355776 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1fc6a948f0b29487cbdf255638015448fef5f41207c8fa96b689d38761ed7761`  
		Last Modified: Fri, 04 Dec 2026 03:08:52 GMT  
		Size: 10.9 KB (10909 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-generic` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b068a7a1f41c40dfff7962d0cdf0d80f8fdaddc842d7810d4410595477598f81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.7 MB (124689046 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42a1aa68d191c27b9db05e9e762eab0b94b8bf9d8c314864c04847b6f010b1e7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:56 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:08:35 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 03:08:35 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 03:08:35 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:08:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:609ceb546e20861e600c8be22835503de43eb9c64dd5c5edc4eca5c1e2aae447`  
		Last Modified: Fri, 04 Dec 2026 03:08:51 GMT  
		Size: 59.9 MB (59912393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-generic` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1fec2ecb00914c41098d2d385c7c92e018840aff624cccb36c1ff16627f0535c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5366387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2459c324d88df541dfb2fbc42f2d51f45843aca4c52eb70271cfbd62f14e2b73`

```dockerfile
```

-	Layers:
	-	`sha256:a2cd4563670a84d86ab75065ee93a841ee62b6d79fb34337a3f60cd004ec5fc6`  
		Last Modified: Fri, 04 Dec 2026 03:08:50 GMT  
		Size: 5.4 MB (5355338 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66faf14c660a16489eea19a6182e7d4c72aa6634bbe302ab15c0e92921a58956`  
		Last Modified: Fri, 04 Dec 2026 03:08:49 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
