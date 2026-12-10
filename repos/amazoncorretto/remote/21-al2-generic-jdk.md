## `amazoncorretto:21-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:d59b3dc3e040e933e806fbcd2aa64d7023eb507b69d7d74abbafb2da0b357a30
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:e94c83b97114b92438a39cb68cfc3f4151d8bd7d20b1e9b2106a9ce1a73dfd52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228856815 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e55208a95775b72687bc949ad730e31aba1db821ed7d159fc7306db541bc2405`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:20 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:20 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 09 Dec 2026 22:11:20 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e68c41f5d12e5925d2a7679d31f35adcee93dd4a8cf08b77d494301471a5c4d`  
		Last Modified: Wed, 09 Dec 2026 22:11:41 GMT  
		Size: 165.9 MB (165918261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:27a2288fabfbdd03bae1a4658d91b8def20374e28396f71489ffb0382e98d3e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5547156 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:580d844af6964b082668226bd80fe7d0cb537afe3651fd10cb2e1ccac233028d`

```dockerfile
```

-	Layers:
	-	`sha256:4af847436e25cd26e586fcc9e973d8236a0bcfeaab5945df090b90b5c1d0c59d`  
		Last Modified: Wed, 09 Dec 2026 22:11:38 GMT  
		Size: 5.5 MB (5536246 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e8d798e74a9e7d44c4e3e45bd8856a93f4d7d5890b1bb34131d8c727ea4cc729`  
		Last Modified: Wed, 09 Dec 2026 22:11:37 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:31807b414517ab1548385e3115b47f5e67bbc4a9820607cf648f91adfa208b2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228925096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1df3ca6b2294757b3971c7f1b437e6db253c4ed7810207688607cabb8237fe9`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:09 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:09 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 09 Dec 2026 22:11:09 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1042b7a59963b2f2713b1a7e003e0e7e40c97c3f7ca9f2e66aba8457ff7f35`  
		Last Modified: Wed, 09 Dec 2026 22:11:31 GMT  
		Size: 164.1 MB (164137616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:208b71d273cbcbf702aa46b96d5fa95d87e5aecc27b4c691dddf30c04ae03caf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5545972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9637fcaa084aab9491a061f0ab5203996cb00f05003e9a639387ffed0f3c45ce`

```dockerfile
```

-	Layers:
	-	`sha256:49e2101f6d26304031fe3972f9185cf047376c2df3971a6620e865b3251db405`  
		Last Modified: Wed, 09 Dec 2026 22:11:28 GMT  
		Size: 5.5 MB (5534923 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:676ac0c3325c9b673fd7dcd8c84bc053ccfa11282d9e32ecb7ef3bd3d18909fe`  
		Last Modified: Wed, 09 Dec 2026 22:11:27 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
