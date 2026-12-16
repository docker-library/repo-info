## `amazoncorretto:21-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:7fe0a5c602c79a7049da8ed33c78c745bc4e364a0f88f7d907e4d41dde7f4997
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:6b16a409417b109cfbc11a2db7ea122d2044217c82ce4d383b457ef21f1b59e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228857877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:569e13fa5111ff766e8bf85adbafd9cb22fbc0706db5ba4f8062b345a980885b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:55 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:55 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:22:51 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:22:51 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 16 Dec 2026 03:22:51 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:22:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3a7dfaf375204e2219b7c8478331141b6910c90fc44dcb64b2b1fb14c207411`  
		Last Modified: Wed, 16 Dec 2026 03:24:22 GMT  
		Size: 165.9 MB (165918208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:612700fb86f85f73cfbe1c76480b4b0b0b043b154011812d70cd71682803ceea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5582502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c66d54beef2e94c39608044e38c4a863d4c7a306a16b58bad64e302d012f6430`

```dockerfile
```

-	Layers:
	-	`sha256:53b6be059c25ea65e90ec8c6ff3cff3812511ac72394aa9548cca5a882ef0807`  
		Last Modified: Wed, 16 Dec 2026 03:24:19 GMT  
		Size: 5.6 MB (5571592 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:440edada2eeef9ae928f3edb62033ec0349f9ccc62b5663e8694ed18d212bfd8`  
		Last Modified: Wed, 16 Dec 2026 03:24:19 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:cdbfa9dbf1b38d2f0520b2d01c9413d98ca147be492656e800d0b6bf88e4a979
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228948718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff066c6ab0e4630c9ea891e8752c93e63fbd9b608e69f6ac860ddbd245a58180`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:40 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:40 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:52:00 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:52:00 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 16 Dec 2026 03:52:00 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:52:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d41e0232c972ec2f653bc29676e6d8368f4d5ad58d795dce1979b5e63ec0e56`  
		Last Modified: Wed, 16 Dec 2026 03:52:49 GMT  
		Size: 164.1 MB (164149257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2d828660e3fb0868a46f4d567c1e51c5ef05e379ec6fd29b7b3d5fd887da6a00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5581319 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a4877147ec69a6e93686135fccd40091cb0500df128df1d47452ce7e3b49e96`

```dockerfile
```

-	Layers:
	-	`sha256:6a2f9daee104a2eac3d77d824286a85805e9e9e16112c80a81c6bc5848942392`  
		Last Modified: Wed, 16 Dec 2026 03:52:46 GMT  
		Size: 5.6 MB (5570269 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32b027d403ff242f99862e941f53391ee99c092838049000a2ba65d4956fbd06`  
		Last Modified: Wed, 16 Dec 2026 03:52:46 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
