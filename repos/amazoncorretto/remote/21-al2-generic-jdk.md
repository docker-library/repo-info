## `amazoncorretto:21-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:72499f6ff08033495a8c1bc53f1831c9c007e7a3d78d78f41517eef94b0865d7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:260d0e96d64b3f2171e7aab48411506ec5142868c8b00b42104e62610d005df7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.8 MB (228829790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5940da56fcb33651d424c9758049cfcda77e734e45f00c98118a65605447179c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:19 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:19 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:55 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:10:55 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 03:10:55 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a8a6ef145f0dff01e7831adf5e0569734ecf8a246bb47608fdcb6bc64912bbd`  
		Last Modified: Fri, 04 Dec 2026 03:11:18 GMT  
		Size: 165.9 MB (165899179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a759b31c7bc6a50e089ccd3206298a233b7ce0b22d03000b22994b905fe94421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5547156 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:342e01bff6c9eca6afcf8294a3c99208668290de27dd8ade9b5e069d774eb1ba`

```dockerfile
```

-	Layers:
	-	`sha256:56ff3ac93d93bee7758c415f4b7d4750d2c5a2a7e7f4231d61992d84a05ebebf`  
		Last Modified: Fri, 04 Dec 2026 03:11:14 GMT  
		Size: 5.5 MB (5536246 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c6af71d843c6497e79282ddf0b6468baabb34b7168c9cdc3bd97204ef738e332`  
		Last Modified: Fri, 04 Dec 2026 03:11:13 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:d0d253a9e2aa04f0ff3c2cb0f09976551d7e150425f164c2312d189e6ee55dd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228889619 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45ef96b93b40556ff891abbc8ab814ee56e1f27239774a069726395018c3e9bd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:56 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:45 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:10:45 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 03:10:45 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eb653877c6725ad20c10c67dc5c049ca1504d43d045a3828c56b605843f125a`  
		Last Modified: Fri, 04 Dec 2026 03:11:07 GMT  
		Size: 164.1 MB (164112966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:84d57fa7aeedca1ae94104123fc8ad3bac598c475ae9b5234d775e2ba7a47680
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5545972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:504ab53e2d802f3d67f6de663e5c6df898164f6bf73e6e2a9eae93c65c7f6883`

```dockerfile
```

-	Layers:
	-	`sha256:dcf418f28b21e0fe4cc5f0a48fb6595b8ac90c27c558292975a64661daebab09`  
		Last Modified: Fri, 04 Dec 2026 03:11:04 GMT  
		Size: 5.5 MB (5534923 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff8628a1fbec6af69a685deb5572f857aa365c05edce5da54389d49181d5cfbc`  
		Last Modified: Fri, 04 Dec 2026 03:11:04 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
