## `amazoncorretto:17-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:c9a0172ec88f316c6b167ac2a9ca2131187ab2bd8d133c288ec95aa717f48153
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:795a409eb1666879080e16e576cac72c187010e18778bb0b94bcee12d8f5ff07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.7 MB (215698378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37d8a0df0094fb26c3898b8c94c31080c9eb1216c764938c2bcc99bf03ca5f22`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:19 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:19 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:14 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:14 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 03:10:14 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d259b0287f97a2f59b4bd3461d4356f0efff16ea21934bace1878f5889afa60`  
		Last Modified: Fri, 04 Dec 2026 03:10:35 GMT  
		Size: 152.8 MB (152767767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e27684caf90fed28df5447332dbf7ad4bd88af45708882184ff00525f05c79b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5547253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:048dba1d270e682cb60b32125d6662a885038aeb07617b3cb2374875e5a8961f`

```dockerfile
```

-	Layers:
	-	`sha256:f8da5cd7e23a71a8ca557619af2055440525a9359c914767a7ad1fe9de3d7c40`  
		Last Modified: Fri, 04 Dec 2026 03:10:32 GMT  
		Size: 5.5 MB (5536343 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:502e23a8bb84797e8940db81a99da05b534a746d734b41f5934ef5a099d379d0`  
		Last Modified: Fri, 04 Dec 2026 03:10:32 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:9a5357591cbbf05b606785822dbcb6cd938646fe2d41672460137e2c65579dd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.3 MB (216283229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc761f56fae06d512dfc3a23c66bcf5175dabc2a9461b36cd7f268fe2b533bff`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:56 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:04 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:04 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 03:10:04 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1565e8bab2f9eb04e51a147aa424ba765e31c1315a7e7996715bf917354d6795`  
		Last Modified: Fri, 04 Dec 2026 03:10:25 GMT  
		Size: 151.5 MB (151506576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:28661e3adfbe2882b3247480ae84aa92aa1b7b8ca9f8426278d95318d16f5c54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5546070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e604a7682dcd6f721070e695363d20f669fecc1a64779644130274cf1839d882`

```dockerfile
```

-	Layers:
	-	`sha256:36770d11692e57e87736efb303b0e9bfcea018fdb752cbed9a555b8977fe1a73`  
		Last Modified: Fri, 04 Dec 2026 03:10:22 GMT  
		Size: 5.5 MB (5535020 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bf9a3be681e437bf32a18ad8bff637e11599c1262bfccb23a331641e942bd3db`  
		Last Modified: Fri, 04 Dec 2026 03:10:21 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
