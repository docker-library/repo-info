## `amazoncorretto:21-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:e233af101e5492712a6b9c95094750f44069b50128569092f5e3fc63166c7419
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:2cf2de0ff721e7964a3b88030c9b479a09a5de53ebb986d3cb2b9336c611f2a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.8 MB (228829831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8b446198619c7902bf0bc615006bc5eebf3ae0d1d6751c0e3b95f256f9248fc`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:13 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:13 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 01:11:13 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dedda4564d27d67e41b2653a5d278e567cec9c36b6d1329c5b9ecd6eba5478ce`  
		Last Modified: Fri, 04 Dec 2026 01:11:34 GMT  
		Size: 165.9 MB (165899220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:981921415d14ba6dce779644d681f467afaa64f545823d4e9bfe0439693501db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5547155 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86aff3dae494f44cd33765efd9155f04a94118d1f894a9d6396d82a6b4ac12ec`

```dockerfile
```

-	Layers:
	-	`sha256:8790e03e3ac255cd7c7bedfd028c869fd52a301f336208f83a6e96f22dc5bef2`  
		Last Modified: Fri, 04 Dec 2026 01:11:30 GMT  
		Size: 5.5 MB (5536246 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5809261dbce285d111a6bc6380df8d8a3d411d32bd285f27fa2c194997b6282`  
		Last Modified: Fri, 04 Dec 2026 01:11:30 GMT  
		Size: 10.9 KB (10909 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:73d18c0831ccdfad033d3c2fc0868d5b3c1c45d5f1ca731edf01714ff33a9e1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 MB (228889670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b04cf3e76bc6eb3cca626afcc2e28949114dd983926793e974a34954931752da`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:52 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:10:52 GMT
# ARGS: version=21.0.13.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-21-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-21-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 01:10:52 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:52 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20e3249ca6763098cc47f064d933243dfcb9e525cce35583e8c871238273fa36`  
		Last Modified: Fri, 04 Dec 2026 01:11:13 GMT  
		Size: 164.1 MB (164113017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0a0777e849447e7205b247bee93ef4b1781376757d33d7694f16fa9a34bf2a00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5545973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a85e482da16d134f831398f0d40f95f1270c0b8b2b33c574fb3c35443cecf767`

```dockerfile
```

-	Layers:
	-	`sha256:1727b3704c8a47dfa3ac709f4b7e2d4d1fa69050056026d22cf5e41f90e62964`  
		Last Modified: Fri, 04 Dec 2026 01:11:10 GMT  
		Size: 5.5 MB (5534923 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:61251b3d6dc98f62ccb9251ae5721ca3f8ae924043ed2f825b7457cc33fc6aae`  
		Last Modified: Fri, 04 Dec 2026 01:11:10 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
