## `amazoncorretto:17-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:15c27b7203aab5019b8940a526db031a1cc5eceb13de834b4c6d311f5a9a0ed2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:545e1558a0b1c7b3d55dc23753519f48ad3c325ddb9e090b6320377f4a1a4328
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.7 MB (215728574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eff4deb492a9fdbed11f5f75994dfad95c56fb4a1db8f73a3edfe88560988bbd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:33 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:21:33 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 26 Dec 2026 23:21:33 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59b9864c5ee793f5350215bd8b5bf0ef7b9dd2d37442684cb5d2b2ca6986897`  
		Last Modified: Sat, 26 Dec 2026 23:22:15 GMT  
		Size: 152.8 MB (152780540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:834668e1f2c6cab0f12a351d65559322f72526a4c3dc0467d8ddaaf9a91d52db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5582601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68e85e3493f0018e1cd25ca9bbcdd9bb4fc9ce90b2ee2ddb812080bda48800d4`

```dockerfile
```

-	Layers:
	-	`sha256:6dc3d197575deb916fd12f6c8abf5c4a0cdc607187aec496409aae345b984bc5`  
		Last Modified: Sat, 26 Dec 2026 23:22:12 GMT  
		Size: 5.6 MB (5571691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd3c7a828cdbf3be357b11e358eec7bda2414962c9872e592af560aed993cf5c`  
		Last Modified: Sat, 26 Dec 2026 23:22:11 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:c2f4675da9577a534f165b63588cdb9292ff8293ccad35cd312f730e3705f22d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.3 MB (216303151 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f4ec4d0b31ccded1a216060f841e231c4e93af68dffd50315a07ee1a234facb`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:28:18 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:28:18 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 26 Dec 2026 23:28:18 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:28:18 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cc364ebdda5a0fe0e7d64f76609210729fbf8b0a9c6e71105f0109af392fcb7`  
		Last Modified: Sat, 26 Dec 2026 23:29:04 GMT  
		Size: 151.5 MB (151519233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:239d6688d46f5cb467e1ed918c22528251c79d8b06984889340ff006cbd44ff6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5581418 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a68a88374fd2ce20ec69bd1fd7eaf4cdf4d74a5595958c92f36767983a138e1e`

```dockerfile
```

-	Layers:
	-	`sha256:eb078402ce3a969f5fe303972e6ee2786500a76330ea04ffc3b6cc517fa9e130`  
		Last Modified: Sat, 26 Dec 2026 23:29:01 GMT  
		Size: 5.6 MB (5570368 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb7e09cd919d90a2f4bab3ef4385c1f4fc838b29d5f7e706664186057a053c70`  
		Last Modified: Sat, 26 Dec 2026 23:29:00 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
