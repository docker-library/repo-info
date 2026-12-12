## `amazoncorretto:17-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:ba9264fca4b4d3f2851ea99c239f47fd2e5208ba281bde4276bf3390c39d94d7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:7f4a87e2c47b9fc7621f69908a77a0cf921c6cc48d969b9b7606dba2992eb70c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.7 MB (215727525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c59052a0e52a11900b3073d77ba21a31df0c7fef758e48e34557e932d7dce0ee`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:24 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:24 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 12 Dec 2026 00:09:24 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12ad998de1516db1e27688e21b052c68c37c3137de0abec3a57911f851c33034`  
		Last Modified: Sat, 12 Dec 2026 00:09:44 GMT  
		Size: 152.8 MB (152787856 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e98421ecb18a89b81614b9c93993c2626a0e0fbe25a9b28ce8c22ac17544805e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5547253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6324cd9fbe66a120170c05b115ec05d61d42c5ae8de89a14d273690272a3c335`

```dockerfile
```

-	Layers:
	-	`sha256:ff10cca7835082f9f35435c39c0cdacdd24abbcfda14594b7ca0410c91dc1c8f`  
		Last Modified: Sat, 12 Dec 2026 00:09:41 GMT  
		Size: 5.5 MB (5536343 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cac01629f61a4294f381f23826dd10ddcdf16c015cfb5a5d8086c110023d1b78`  
		Last Modified: Sat, 12 Dec 2026 00:09:40 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:5545dfea0c7b8e2bb9722ba5328e47e0ad8a24f99ef328747b588b2270e03278
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.3 MB (216342438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54f58ca83c205e9cc1f16052ca34868efb5b158f6ffdd1eb7734fd99e4954f5a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:12 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:12 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 12 Dec 2026 00:10:12 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaf6c97b9a7b1abf23c8d0690e421755ab14c70c9a828958052d2308cfb945a2`  
		Last Modified: Sat, 12 Dec 2026 00:10:32 GMT  
		Size: 151.5 MB (151542977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8b4a85b9ec8ccfe723a6c9622ef645f8fb85224310560f9e6775e2b0097357df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5546070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab7a0a30ffd1043f8d27b1d6cbde2f4cda405f62ad161342bbc40d202a80ec3f`

```dockerfile
```

-	Layers:
	-	`sha256:c3f7f31799455c9dedb847ad87a11a31b17d368f2b892d8de2dfa9cc84ee59f4`  
		Last Modified: Sat, 12 Dec 2026 00:10:29 GMT  
		Size: 5.5 MB (5535020 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a60db368200c182b913711eccc02969591319de942f7a25c5a0c5888aea687d`  
		Last Modified: Sat, 12 Dec 2026 00:10:29 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
