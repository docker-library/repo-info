## `amazoncorretto:17-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:01a723157ec77042663f12d1e57ee40b2fa79b616aea828c65d30b526b2254ec
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:57b2b9c13c89ac63302ba5b8efaa9bbe276afde1f3faa88f3230066b8dc34426
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.7 MB (215727457 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30eb717ec293388c076b634c66b790260fc24d90cb1a592331c704237f347240`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:55 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:55 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:12 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:20:12 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 16 Dec 2026 03:20:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b45d7d1381ebe3a19182e62dc5893136825ecb7df37d0b822789239808731d7b`  
		Last Modified: Wed, 16 Dec 2026 03:21:02 GMT  
		Size: 152.8 MB (152787788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:eaef219f5d68c300473dd5e1c7d60bb9edfa2f2dba58ea23ae97c8e6e46c5c71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5582599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c0e3a75733201ddaa5b4b220657f753635f9d6a2f2bfbe9c4ff4441b47e109c`

```dockerfile
```

-	Layers:
	-	`sha256:ed3cb44251d31f6b472f7171e40d59839f3d04e1a4dbd9bd55c04579dbed3aef`  
		Last Modified: Wed, 16 Dec 2026 03:20:59 GMT  
		Size: 5.6 MB (5571689 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9818c183f8f6eb2a5cdfe0f01aa1201181194615b78c68417e04469f71a4977e`  
		Last Modified: Wed, 16 Dec 2026 03:20:59 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b8a5162133ff0b7626307e99a326cd2dc962b41842d610a7ebae1e6a148bf3d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.3 MB (216342430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db42283b6ab52a29ff35114b6544b7c5353b9e90f09035ec7d2529ddb76e2a11`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:40 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:40 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:49 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:50:49 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Wed, 16 Dec 2026 03:50:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571c426a5fdf0207b2b8fcd837a46af9d7a8c608e3040e727f890ff06f50d700`  
		Last Modified: Wed, 16 Dec 2026 03:51:44 GMT  
		Size: 151.5 MB (151542969 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:16ff90d81b922d4aa862e8ebe08800fce749de0d076b3f93a5af2c7d4dfee2a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5581416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee109daa7fd1c5c8370a17a14c237be64fcd4118876f30d5915bcbd1d7c728c2`

```dockerfile
```

-	Layers:
	-	`sha256:e52bed18ba4e13e2a20306865d2516fec89482c0a90a899b8b2cdd3256bfa3f2`  
		Last Modified: Wed, 16 Dec 2026 03:51:41 GMT  
		Size: 5.6 MB (5570366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f50ecc571f8c360f08ac1d41474dfea0b53edecea9fa117aa51c0802584cf8c`  
		Last Modified: Wed, 16 Dec 2026 03:51:40 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
