## `amazoncorretto:17-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:47c9ee0ec5eded7e6aa30002b97540ec74779ed6e9ff9d62b4f4ac1db05fc47e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cc14c31a0bc9ae381c255e4e810782e48607e278c9e41558199a8d05125ab81b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.7 MB (215716503 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c98461b95e11ef8bb3d1fea265402900653f440b5a19fb46329bd103ec71529e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:15 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:15 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Thu, 17 Dec 2026 22:11:15 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aff95479a794b42241e16a852928b6af538a72a46dd766e276e79dc8a4c892c3`  
		Last Modified: Thu, 17 Dec 2026 22:12:00 GMT  
		Size: 152.8 MB (152781389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7dd458d3868b5195ad49a185aac7147703b80709f546eaa1317d9e8b2512cbb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5582601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48250c4ab6bd77ab2b2a3a3e14bd3af34f997fdec057f8e66a26674ac736ec01`

```dockerfile
```

-	Layers:
	-	`sha256:1b178f432157deea6a20d9273f2ce0a8d482cbef9b9552106daef7883cc4584c`  
		Last Modified: Thu, 17 Dec 2026 22:11:57 GMT  
		Size: 5.6 MB (5571691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0e7358b989c9c6a62a21ad7f793df9dc9a64aedd2800096211ee7440b2fae05f`  
		Last Modified: Thu, 17 Dec 2026 22:11:57 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:77200445f68a8dfb0ff1534a7fa618a76240e7cd8dcec122623f1671515f0911
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.3 MB (216316576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db82847dfa9f12b37b58d48ed9a392eb27f22833a6610a2c0eddc42ad5a19edd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:53 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:10:53 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Thu, 17 Dec 2026 22:10:53 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88835e35dc0837f51cb34fd11b41977f1da1d3a1f1e53a6cccd31b7e93c4070b`  
		Last Modified: Thu, 17 Dec 2026 22:11:43 GMT  
		Size: 151.5 MB (151521992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6424c6636394a13144f83800a6758f63bf90e6646ab682edd60fb38ff0c70d55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5581418 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d231b742020252879aaa20a4592c5f7317db7d444e0ec61d8119b5283629e438`

```dockerfile
```

-	Layers:
	-	`sha256:0932406f76eb42ad2afa19d929ea69b72ad3c5813b1e5ec796d55805db9b0954`  
		Last Modified: Thu, 17 Dec 2026 22:11:40 GMT  
		Size: 5.6 MB (5570368 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a54f8ab6a0f3ef803f546fa300f0940d751c90c60ddeac293931fe11378eaa45`  
		Last Modified: Thu, 17 Dec 2026 22:11:40 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
