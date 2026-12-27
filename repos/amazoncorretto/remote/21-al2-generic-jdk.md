## `amazoncorretto:21-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:f90180d37ee84e303aae2dab7a5227a29a7a8dabc6c0f6e023c05e1a35985c92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:54c8cdc6139d71acf783b673fb289d4bf698956aaf9237510876795d8d917ff0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228857905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14488674e859e29d6eced8a245ee20af64a88125d0bad62f2fba475d6628e2cc`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:22:54 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:22:54 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 26 Dec 2026 23:22:54 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:22:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c69eff81549c7475997a51daa728401e04976338ca5cdb8a3dbee430fde64b`  
		Last Modified: Sat, 26 Dec 2026 23:23:37 GMT  
		Size: 165.9 MB (165909871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:57e01cdf713f4feecf4473400a891ff08f5b0245391a4fe55b512086c890bbc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5582504 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b45193d91387a01e9b7a5cf3f8cd87f55ef23be49ebbae0d51d48c6c69234f6e`

```dockerfile
```

-	Layers:
	-	`sha256:350cd55f01ae3d620626ee1f1d06afaf053d0587106729c9c107c0dda9b86e42`  
		Last Modified: Sat, 26 Dec 2026 23:23:34 GMT  
		Size: 5.6 MB (5571594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:60850d46ba2ef90914d55a92defca49cfcfc3ff88c4bb584f7db5fc3d9378296`  
		Last Modified: Sat, 26 Dec 2026 23:23:34 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a2e9144e4d7b42c635208717309c0beb28db0633f3bf4e0bfec6ffccd7483a08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228900659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7491441f57f6b4158136582d0a3d6b04fed384bd8f41df5b9cd51505a15e2df6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:29:22 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:29:22 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 26 Dec 2026 23:29:22 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:29:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc4e169db079aef1b1b12aa92ae6bce651444e175bfd6e64fca1c691570c5341`  
		Last Modified: Sat, 26 Dec 2026 23:30:08 GMT  
		Size: 164.1 MB (164116741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7c0d2299ab7643fec96cd9c29a8ae619a72bd10e9afc0266fed7e2d015a6c459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5581321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06d5a506bb3ce97778a6b657c9fd0f79181a0aa660092db2293eab9ee231cc0e`

```dockerfile
```

-	Layers:
	-	`sha256:51cfdb46f6540dcc342b2cca494fbc15175e7db346d04e1d35ac7bfa8a119220`  
		Last Modified: Sat, 26 Dec 2026 23:30:05 GMT  
		Size: 5.6 MB (5570271 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a1872e971fa82ec00836fca13409140081e5e2fc8a77062b689affd9706dafa`  
		Last Modified: Sat, 26 Dec 2026 23:30:04 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
