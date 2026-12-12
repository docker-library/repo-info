## `amazoncorretto:21-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:8ec3c0edb626f137c432030a99ac581b3992ecc9a3bdff81527717f63cf7f741
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:20e30eae01d1a7710a8fb62e33c902311db966ecabec5b2dd86a2ba257d36e9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228857910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:149d0df8bf37366bfc9c9ab36d5e8ec3df6aff36fb403c56891cfc7fa3fe3607`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:08 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:10:08 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 12 Dec 2026 00:10:08 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfa18cd1a796e73702906906910a69c9f01786c7fb9ce7cc3ce8bd2459e7f2ef`  
		Last Modified: Sat, 12 Dec 2026 00:10:28 GMT  
		Size: 165.9 MB (165918241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8147a07d38e4e2db1e24521822d6585ce092778636d56d03049f4a2e6efcb7a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5547156 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a7b77241b2e7a999732ee1e52b1056a89280979235c98b2a29c68f10da79548`

```dockerfile
```

-	Layers:
	-	`sha256:597ff050dfb33910c750c069f7f54b49ff74816ab79e2125fd02ef4e9ee56d20`  
		Last Modified: Sat, 12 Dec 2026 00:10:25 GMT  
		Size: 5.5 MB (5536246 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9d074b3f102ac7a21e555e141695d7a7fc5c479978c54e941950b21d8925686c`  
		Last Modified: Sat, 12 Dec 2026 00:10:25 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:21ed95988a2f6a889dd950a7a17ed32a2af4ebba1b3f9682a39e93b96a74e921
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228948891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c9df20290c9335856336f242491c17215d40e03e567ad58f4f769ee50a9b422`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:59 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:10:59 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 12 Dec 2026 00:10:59 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1059a6624a5baad37172485edae8651c7f63fc6382df7471ffddc7e550bae133`  
		Last Modified: Sat, 12 Dec 2026 00:11:21 GMT  
		Size: 164.1 MB (164149430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9ab8607c1bd1786d911cb09c93a8e6915381b961c4ee3d7e5f8280960445fb6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5545973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9895fbf67563d245b5234c6283968fc1644c9e6194493cfb343f2d9ff328f3b0`

```dockerfile
```

-	Layers:
	-	`sha256:ed8185a1d88bdd237fbaeb969fbf45131546cecb43ed8afe03c788c18b42d992`  
		Last Modified: Sat, 12 Dec 2026 00:11:17 GMT  
		Size: 5.5 MB (5534923 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15692404d3661cbc32e676416c2617ca1adaf944595eed8030288b9b4c2fd82b`  
		Last Modified: Sat, 12 Dec 2026 00:11:17 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
