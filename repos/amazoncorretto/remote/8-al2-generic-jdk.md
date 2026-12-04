## `amazoncorretto:8-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:048874b383d9d401286db8d156f617c858bc5df93a2a26b8cc0385c1a2c6b200
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:25c33e118c62c35419d17576e60d44872f5fb7e7a286bed5d43a576557690108
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (122957614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecb44eecccf6adb2bedccf3ebba0b0167b6ad96c7340697f28399a96e898b5c8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:08:46 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 01:08:46 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 01:08:46 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:08:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29fbf06c53ce67753782a14c415778033040966898c08b4dd0197fe3a5a51e6c`  
		Last Modified: Fri, 04 Dec 2026 01:09:02 GMT  
		Size: 60.0 MB (60027003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b7326935581df873ac0f460732f35c797c59cb01dae26d5e94200aa53fcc5fd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5366685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7c18381b68a4d1f84d1a8620502026190c1b5e41388697843b808be27b08181`

```dockerfile
```

-	Layers:
	-	`sha256:a8a83b887cd5c8d7f995230b3d635bf34cbb889fa534956f8d1fa5050c23ded6`  
		Last Modified: Fri, 04 Dec 2026 01:09:00 GMT  
		Size: 5.4 MB (5355776 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64e3f293dc2cd1964f40b387ecd362ef3423b13911c5c9a573d87b78b3b1320b`  
		Last Modified: Fri, 04 Dec 2026 01:09:00 GMT  
		Size: 10.9 KB (10909 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:48875d9a3cca11e4f44de5bce894e59312caeb24d3c31c23833e940f69149124
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.7 MB (124688994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e99120418dc3e1afe83e240fe8fcc505b6698c6bf23da52b3fbabae83b03a39`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:08:39 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 01:08:39 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 01:08:39 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:08:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ee6b696158b3750fc1f443c5875eef5c42c2c61563f39b2b73dafd05a4bd255`  
		Last Modified: Fri, 04 Dec 2026 01:08:54 GMT  
		Size: 59.9 MB (59912341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:fe4093f83bede7e7f0b0029a00f2a055c52ef889f424fcb75b3733fc0d67c98c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5366385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf8acd7528b14dd684c24d2b599246a312e466aba260455ec1fc731df5ac9874`

```dockerfile
```

-	Layers:
	-	`sha256:a69a483e9aa05662bc244fadb8f023875567ae8433a9b822579471705ea47278`  
		Last Modified: Fri, 04 Dec 2026 01:08:53 GMT  
		Size: 5.4 MB (5355338 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26536a0e0679eac5a282f420b6c702cc85fe5fb0f4243e157a300acb9c0a771e`  
		Last Modified: Fri, 04 Dec 2026 01:08:53 GMT  
		Size: 11.0 KB (11047 bytes)  
		MIME: application/vnd.in-toto+json
