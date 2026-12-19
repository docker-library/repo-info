## `maven:3-amazoncorretto-17-debian-trixie`

```console
$ docker pull maven@sha256:33f8d4140a9443916bf98e5950756155c53718c54ba34c6c394d0ec9c16c2d26
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:93388f7c12a223971ec7bf76b1c4e940b36bf016e560dd90bb05d719ba882112
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.3 MB (241309396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f629773915f4a830517d36fdb514ef8f2a463e5ecea5205dfef53b4dfdd8d195`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:20:31 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-17-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:20:31 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:20:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sat, 19 Dec 2026 03:20:31 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:20:31 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:20:31 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:20:31 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:20:31 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:20:31 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:20:31 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:20:31 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:20:31 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:20:31 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:20:31 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:20:31 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98ff4e49c55ae9156d21c57c4b951538cf5f1677ad94e358266e5b33bd7c093a`  
		Last Modified: Sat, 19 Dec 2026 03:21:30 GMT  
		Size: 202.0 MB (201977067 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad965d3249ed556a9a3db8d0e2d8b4eeb6b74ccc60379affc4e1b5c8708865db`  
		Last Modified: Sat, 19 Dec 2026 03:21:25 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a21d59f2185002436593bbbec73aeb5b4a3974d7ffa6acb314f47d09c6f31c7`  
		Last Modified: Sat, 19 Dec 2026 03:21:25 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04a154cac4777d0752c04c3b8c0b957b0cada69899e65527c98343e0289da65`  
		Last Modified: Sat, 19 Dec 2026 03:21:25 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:40c215025e1a6506873bbaa0f85565c52963d0bca31cff35672936b8344b845b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3176067 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fbfa841ff65d82815f96da5457d5e18edee6c2fdfba6b2a9255d32705bc9c79`

```dockerfile
```

-	Layers:
	-	`sha256:c103d4e539cbe6bcec4cc0ca66227f11d3ed42efa3b9b6571427f5364704db00`  
		Last Modified: Sat, 19 Dec 2026 03:21:25 GMT  
		Size: 3.2 MB (3158538 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d28139c9dfba1b8325e73f4c8d25426fa4d0e926ab69ea9eadd4c5e5348faad`  
		Last Modified: Sat, 19 Dec 2026 03:21:25 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:48d549e7c3128a7ff9d4f8abcef499602a66490f5e30cd71a47d406b588759f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.3 MB (240336633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af4a2a3dca2d9b4e1622d4f1a67a35d8863272af03288add327a7722353b13f3`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:29:55 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-17-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:29:55 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:29:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sat, 19 Dec 2026 03:29:55 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:29:55 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:29:55 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:29:55 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:29:55 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:29:55 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:29:55 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:29:55 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:29:55 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:29:55 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:29:55 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:29:55 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046a9da39fd20d383ae9ba4263333bf3ddff7a26bcc7d8379b18db6559e7fa71`  
		Last Modified: Sat, 19 Dec 2026 03:30:49 GMT  
		Size: 200.6 MB (200649829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1413ede3cc5764e990d05f9df941c346ab071219c412b74f3ef71c147d0b6e20`  
		Last Modified: Sat, 19 Dec 2026 03:30:45 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21f1b97fba1001151bfe8fa5e3a7b3001997ef0e1b930dc277c7f88a0e34c828`  
		Last Modified: Sat, 19 Dec 2026 03:30:44 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ae57a483287c0f1ae64f5aa034f85ac1f3e9f40634a3ab91db284df06a74811`  
		Last Modified: Sat, 19 Dec 2026 03:30:45 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:caf89f5c08b0542e30c91e8f97433aa470ae8db6dead4cc9916e2e976e23c0ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175919 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0dac9e39ae556e5ec0a7fdf8f5e5acabdae9a75bf1697b96cc44d982ac5cb6b1`

```dockerfile
```

-	Layers:
	-	`sha256:6c168e86ed8088e396d6510c0f86fbdd055d9566a100ea7e7465c37b5b5a41b5`  
		Last Modified: Sat, 19 Dec 2026 03:30:45 GMT  
		Size: 3.2 MB (3158221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ffc5cdf29981bf7ec8765679232daad25406d84eb4a8c2601a110554916e831a`  
		Last Modified: Sat, 19 Dec 2026 03:30:44 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
