## `amazoncorretto:11-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:9d20fd90cac13499ef5682d8019e5f07ddd944763c2697d8eb555f1526d4fabd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:7fd91ab071694b02a6784cb23cfdb80cb0d255838aa85a0c5d61e9aa5cd343b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.2 MB (211209505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56ad16dd4c2a4d0269d266159a9256a02d04ac90ed27715fb3cb12a7e36f179b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:35 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:20:35 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 26 Dec 2026 23:20:35 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e50788c7da0b4e1dd90361d98a6d13afaebcaf84e0c3fb7400b702c530b8697e`  
		Last Modified: Sat, 26 Dec 2026 23:21:17 GMT  
		Size: 148.3 MB (148261471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:478ad27d6e6af9faf84aa3984d8c0949e4b7bdb30c615f972e758bd34eccc95b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5589094 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:614eb07c888f6735201e49c323f57f408ff591127fc6652258d35ae6dca9339e`

```dockerfile
```

-	Layers:
	-	`sha256:2aa6fb083907197082a6c55f5107e5d1efcf0a4b2eff2de4a1759232220340ee`  
		Last Modified: Sat, 26 Dec 2026 23:21:14 GMT  
		Size: 5.6 MB (5578184 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:716e34a3650f7dbed5d6e1c874ebef465b695c0e89d1ea78cfd1e53927622264`  
		Last Modified: Sat, 26 Dec 2026 23:21:13 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:ce6ea057da3d8cfea65c3146974119394cb2c0c874cf4d45108c9c3a19d947c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.2 MB (210175616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a1347488366d4ba2abc4a4d576468027b9a72876b0078bc2f785b43c0796285`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:08 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:27:08 GMT
# ARGS: version=11.0.33.1.1-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-11-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-11-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 26 Dec 2026 23:27:08 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38d4d3cd4abce71c6d37975b6e96dc7a838cc432cbe4243e81d820df71313b74`  
		Last Modified: Sat, 26 Dec 2026 23:27:54 GMT  
		Size: 145.4 MB (145391698 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e49a4b838000056f15a26994ff7e37eca0fc21fe239ff51d440b60d5a4c4f8bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5588716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4bf67a1d82f501e3dd295fda1b57101f5002e81fd0164fc7d270e0c1ae106d7`

```dockerfile
```

-	Layers:
	-	`sha256:1d40aa3d4f0093b8a17f0ff4cd6672bea25f42a6dcb06b312edb44a69b4054c1`  
		Last Modified: Sat, 26 Dec 2026 23:27:51 GMT  
		Size: 5.6 MB (5577666 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96b7783ae97c124cd5c77e84e5f6391a920efbee4aa0eef57eee77f5324f77b7`  
		Last Modified: Sat, 26 Dec 2026 23:27:51 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
