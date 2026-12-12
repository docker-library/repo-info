## `amazoncorretto:8-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:7366f5f7b1a1dcdc2ff9ecd6f05778406f49e3c4b0cc1d777acd22dcddd56213
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:22ced0ebe9965f8080fda881df0f67f9a333626097af5c2931c7a08b9ff0449f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (122996000 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98c9e2099b7dd04b5cd3a8783701cb896937b53fda37f4227fa7ef7937d11fae`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:08:20 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:08:20 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 12 Dec 2026 00:08:20 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:08:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f67f4422cb18b6be0b0faa214530c9e7cd0d6a25f72ce938c68a05b3190e28a9`  
		Last Modified: Sat, 12 Dec 2026 00:08:35 GMT  
		Size: 60.1 MB (60056331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e7c4ab9ff76de63fd965b4b3b8e16e92386b613666bd1cc242395b958964aaeb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5366685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc74e302551ac80d224fd8bf6a0fd46a82d7b3767af8ad78ae88d89e7c3295be`

```dockerfile
```

-	Layers:
	-	`sha256:19ebb18ee2bc263eb7c811a8d7cbd06466559bcc98e3dcdf32454186984727c8`  
		Last Modified: Sat, 12 Dec 2026 00:08:33 GMT  
		Size: 5.4 MB (5355776 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6254d76b69e2bc334162aa6294c09dc87510c08758591310a39f5fd3a6214cc9`  
		Last Modified: Sat, 12 Dec 2026 00:08:32 GMT  
		Size: 10.9 KB (10909 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:9a51340a0d7583128601e693237c25709413d3776049e8ed5259afec007d0407
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.7 MB (124726324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8615376d2f2dfeb0e581918d7adb768873d981d1de53252422e5ca7147d2f7f7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:18 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:09:18 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 12 Dec 2026 00:09:18 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:18 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3335d36e234fc1d8aa13ce299b97161d1ba9754dcd133b26652e6424c829f673`  
		Last Modified: Sat, 12 Dec 2026 00:09:33 GMT  
		Size: 59.9 MB (59926863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:57bc5697b37f0ebd18dec9c3265bc8445856b3e4022e02772ddc899bb96f9774
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5366387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5d4bc21d4a965b0254a9c1409b04f5502adf34c1fb1a9306eef998e6a399f58`

```dockerfile
```

-	Layers:
	-	`sha256:d3e278d64db597df68daf7815b4b76a788445317989c39730cf3c1811b2dd749`  
		Last Modified: Sat, 12 Dec 2026 00:09:32 GMT  
		Size: 5.4 MB (5355338 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:800111a8910c7a084e55d090069e58ec03a2ad1eaf5aabbb6e1d5313faa58b2a`  
		Last Modified: Sat, 12 Dec 2026 00:09:31 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
