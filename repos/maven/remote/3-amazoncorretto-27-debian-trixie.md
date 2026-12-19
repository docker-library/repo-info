## `maven:3-amazoncorretto-27-debian-trixie`

```console
$ docker pull maven@sha256:0cc87dc2dd98e5965b6be8ee5d055410fcc62de964aafacba5d31b9a912b3787
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:863e827457a0049845b377e14f39905b0ea46bfe67d538f48e71bb5790ae7fce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.2 MB (277213781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d83015a0fc348da3d895eb6e590c948b1298a8ef65502ca7e10c86cfa815de3`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:11 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-27-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:11 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:21:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sat, 19 Dec 2026 03:21:11 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:21:11 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:21:11 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:21:11 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:21:11 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:21:11 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:21:11 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:21:11 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:21:11 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:21:11 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:21:11 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:21:11 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6f639a5f135646046905f439c58e55f74e7f1fca6cdfb9e050586a442b409c9`  
		Last Modified: Sat, 19 Dec 2026 03:22:02 GMT  
		Size: 237.9 MB (237881453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb3da057b0a04fc4c55bb6d580f30e1cb8c874891d96a33c50f961f12e6546a2`  
		Last Modified: Sat, 19 Dec 2026 03:21:58 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8647f28e4ede96fc3d3e8e17b1891939c533a6cf91c5473ffe09ba8ddf56aa6`  
		Last Modified: Sat, 19 Dec 2026 03:21:58 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aed5fa861d5f44775a519149bec11a0a4f1e4c73c6f581227d86de76104544ab`  
		Last Modified: Sat, 19 Dec 2026 03:21:58 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:dd246002b5fa64c0c6cdd899f9223af152ce16dfebd9002370a82b8e2af44491
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3170632 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f80af5ba42693f97d57a0975aecbcf2aaa5a13331f18285851f2a4c3280687d`

```dockerfile
```

-	Layers:
	-	`sha256:35d25c4e87e58b3fbc5b0a18517a63bfb078b514cf16e716335bd985ab5177d0`  
		Last Modified: Sat, 19 Dec 2026 03:21:58 GMT  
		Size: 3.2 MB (3153103 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d5449e00838fe149724ae8c35e91195438e56f6f328d8f513375b903d2cf608`  
		Last Modified: Sat, 19 Dec 2026 03:21:58 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:673c654a42441b8a2b1b06516a766f892dca47d2f245f27f2082f418cceb06b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.3 MB (275307734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1980ddc38c3350df67c8b8684a493fbe0d3d09da3bf157087a622e0a17e68437`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:30:54 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-27-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:30:54 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:30:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sat, 19 Dec 2026 03:30:54 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:30:54 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:30:54 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:30:54 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:30:54 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:30:54 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:30:54 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:30:54 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:30:54 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:30:54 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:30:54 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:30:54 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11dcda72149d3b9c885fd5ad408dc2f288d822c977629162d0884aaa12a952ad`  
		Last Modified: Sat, 19 Dec 2026 03:31:52 GMT  
		Size: 235.6 MB (235620929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a38153d3a2b1cd52897bb1ba325bef12b7aa558a171000265f4b3facfcbc63d6`  
		Last Modified: Sat, 19 Dec 2026 03:31:48 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cdfda41f9a4dcbb50d07092effc2d990e8978ae74bd1c09990d8f829d91106d`  
		Last Modified: Sat, 19 Dec 2026 03:31:47 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f18844671c5d605cb0731c2bc6d4b3c9555f9ac5a2bee473fa73b37bbe5f76c`  
		Last Modified: Sat, 19 Dec 2026 03:31:47 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:abd78c2a8fc33d2912721438ad9548b1b3405db874d8cc1d10e46325ed2975b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3170480 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a423a350d50e4c16e7e2d440f4f197c4d15ef616274faccb36c40228f2d561a`

```dockerfile
```

-	Layers:
	-	`sha256:8cc4957aa4fa94a34cc39d269e6746063b22fd746c445d3a1e67c3337edb8309`  
		Last Modified: Sat, 19 Dec 2026 03:31:47 GMT  
		Size: 3.2 MB (3152783 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09e3c114b896f2c9121d8d7fb706bdc8d7fd56a956028972313173cbfa95f094`  
		Last Modified: Sat, 19 Dec 2026 03:31:47 GMT  
		Size: 17.7 KB (17697 bytes)  
		MIME: application/vnd.in-toto+json
