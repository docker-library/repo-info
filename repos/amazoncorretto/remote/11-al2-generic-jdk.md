## `amazoncorretto:11-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:8ca50b7042e432e14df73ab7d17e69feb8c1cb8de8ea6f9f70fa81e916c4a950
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:249f4043981609106efc3c76b838a3febba224fae5fc9ee7412b42f000691175
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.2 MB (211185586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6099d8f43dc5e7167d0f85c5fe1a1040ea0693011f311eb918284ce4920afb1e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:14 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:14 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 09 Dec 2026 22:10:14 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93d60654e88845e5718a5c1fd937c45746e61b7e307b3b92ff31b06f407f87a2`  
		Last Modified: Wed, 09 Dec 2026 22:10:33 GMT  
		Size: 148.2 MB (148247032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e8c4d7b1d32298eee247aa8100a4882d8166a7a48da3cfbcb875ae46f3ad7fb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5553746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f8c0e3e5376f352efe57308a3799b7f421b8146d260820f23964738254599ed`

```dockerfile
```

-	Layers:
	-	`sha256:794a1131f8ce503dacaa90187aac307a39a5a42b9852ab4c7c658c8c407bf479`  
		Last Modified: Wed, 09 Dec 2026 22:10:29 GMT  
		Size: 5.5 MB (5542836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c358ad7c23da0eedea1d8510dc7f02e39596876f7e237de4cadab1cb09ab8cf`  
		Last Modified: Wed, 09 Dec 2026 22:10:29 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:7e9a44ec498cb0143d2fde72c6e16c800e2864f68a79c576f553c22d7979342f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.2 MB (210198514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46754ce637f9504c01dd9bc780ce128eeb98ed7ff3083fde7deca90a3996b62e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:41 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:09:41 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 09 Dec 2026 22:09:41 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:260b101c25aaa4dc5b81c87a1e9790199a6a516600c0a0b7f3f94ac106d14115`  
		Last Modified: Wed, 09 Dec 2026 22:10:01 GMT  
		Size: 145.4 MB (145411034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0d083f07e3beb2e9c4057194784d4d02aafa4504b7f913fb19d3d57a40d6d512
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5553368 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd0da7e8e0342fd62abe11117f1e9c456d3617e2b85cc0048f24c80a32da17b0`

```dockerfile
```

-	Layers:
	-	`sha256:088f66b1a05353e974f421bc9731c6385d1760dfc00959c5aa577b6206e4ef7f`  
		Last Modified: Wed, 09 Dec 2026 22:09:58 GMT  
		Size: 5.5 MB (5542318 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:122551f785cfd860c3399329ff62cb2a834c58d70c7d5843c413af9554f8bbf1`  
		Last Modified: Wed, 09 Dec 2026 22:09:58 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
