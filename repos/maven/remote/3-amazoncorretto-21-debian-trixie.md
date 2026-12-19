## `maven:3-amazoncorretto-21-debian-trixie`

```console
$ docker pull maven@sha256:494f44fd2a3d892bd115c027369eefd06034a1d3a2403508e4bcb3621b735011
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:a6acb0688a6add6b7a9a97a30651ea6d549f104f6b90c43765da8f0df468e6cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **256.5 MB (256487498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7caa92f143a7a4418187d75a52ee5a3b956aed2c409454ef42d991d3b1667d0`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:20:55 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-21-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:20:55 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:20:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sat, 19 Dec 2026 03:20:55 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:20:55 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:20:55 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:20:55 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:20:55 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:20:55 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:20:55 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:20:55 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:20:55 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:20:55 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:20:55 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:20:55 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:add8d0c8a9298d79a42f7661f7c36cbaf36b615c6ba122d5328dc4790197b24e`  
		Last Modified: Sat, 19 Dec 2026 03:21:42 GMT  
		Size: 217.2 MB (217155169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09a66a3acb333236e3c03fedc7530d4b8a101f1ebc091b4d85f737984a4169a5`  
		Last Modified: Sat, 19 Dec 2026 03:21:38 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cedbea005241458ad86c42b2015a345fb853b3a8f21918a6813b45b9135fa905`  
		Last Modified: Sat, 19 Dec 2026 03:21:38 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2801443630cd0f650040d543e682671b7299e9946709e2acdc22271ea98aaf95`  
		Last Modified: Sat, 19 Dec 2026 03:21:38 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:116ceb40cea513eeaa0f84ff498bc1d55ce0699c90cce96205c2dafb193e119f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175970 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:251cabe71f568abf827a7e456d42660175a41521e218f82e1bfa2d51068d3c49`

```dockerfile
```

-	Layers:
	-	`sha256:3c351ea8008120f9d06e8e00dff73323de20ffbb13e48b5f200862f510ba808c`  
		Last Modified: Sat, 19 Dec 2026 03:21:38 GMT  
		Size: 3.2 MB (3158441 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a9c6712fe3dd2e656a9a22cf82d6d7d31788a538978b4233c8b50bd946c0bae`  
		Last Modified: Sat, 19 Dec 2026 03:21:38 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:a8cd90f2b96137770ea1a8a8fe671c461fb293fa147707dbf272da91785bd66c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **255.0 MB (254985948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:621958b582a14ff0993dd183992e18020d4baae688878b312a7fb4cff5a34166`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:30:20 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-21-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:30:20 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:30:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sat, 19 Dec 2026 03:30:20 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:30:20 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:30:20 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:30:20 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:30:20 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:30:20 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:30:20 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:30:20 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:30:20 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:30:20 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:30:20 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:30:20 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cc34bbc5728e6415ec1d16a754f7d434389041a62f41d991dbab20b27c69768`  
		Last Modified: Sat, 19 Dec 2026 03:31:32 GMT  
		Size: 215.3 MB (215299144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06f5137b312f0777561238e1871c3ee1d2fc99597df2297fbdbbf031164952ad`  
		Last Modified: Sat, 19 Dec 2026 03:31:28 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88b4383be07ef5efeb8b253bca58089e812a352bfc7b8367a0628160ec8ddc3e`  
		Last Modified: Sat, 19 Dec 2026 03:31:27 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee907debc0f97068be8e95c0a53c5da8f8b74b5ba33af52aa6454860edfdbd49`  
		Last Modified: Sat, 19 Dec 2026 03:31:27 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:63a37199f51f53c6dc4bdab07f10ea3d1997b7a290af11e118ed96c541e4d932
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e18be12dff405d7519e2f5db47311616216332be806f5c3afd1958bfdb5cbb6`

```dockerfile
```

-	Layers:
	-	`sha256:c08374aa86a1dfc5742c5c1b713f3e464875f5f9d9fac10f2f8e43c3d0d558ae`  
		Last Modified: Sat, 19 Dec 2026 03:31:27 GMT  
		Size: 3.2 MB (3158124 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4ca646d598c94c12341deb59820e190d18cca3465cd4a51531b92daaab7e2e25`  
		Last Modified: Sat, 19 Dec 2026 03:31:27 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
