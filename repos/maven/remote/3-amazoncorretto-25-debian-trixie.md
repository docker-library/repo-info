## `maven:3-amazoncorretto-25-debian-trixie`

```console
$ docker pull maven@sha256:f5941714d309533a67bcaf90b391187003c9f5666cbb87440cb7c13c29212785
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:9c66a2ed9af854faa901cdae78c6730a7171a086827af9a70ce9cd459403b5a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.0 MB (274987985 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0a81ad208530209c494cc769d438e1ce48f7906720f29c4b42171d52f718aaa`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:10 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-25-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:10 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:21:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 19 Dec 2026 03:21:10 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:21:10 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:21:10 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:21:10 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:21:10 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:21:10 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:21:10 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:21:10 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:21:10 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:21:10 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:21:10 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:21:10 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:215ae93921badb28224c6399f37e9588c40d49843a5f89af5c94c1c07dd7c223`  
		Last Modified: Sat, 19 Dec 2026 03:22:04 GMT  
		Size: 235.7 MB (235655656 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568bf34d1c2b198820422b9e00d3478d158d3ae569901377d26f22011cc1f08d`  
		Last Modified: Sat, 19 Dec 2026 03:22:00 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d46f3f772e6956911e6c0144d209d70f0f0927f343d41bc6399649e8870d6b03`  
		Last Modified: Sat, 19 Dec 2026 03:21:59 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c7fccf6e25b09d5b8bf2ac74a3e7eb464191cc601cdad50f18f5f516e0619b2`  
		Last Modified: Sat, 19 Dec 2026 03:21:59 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:60b164551394276a74e7ce604f0dc54d7dea61e81af0b5c30c85a67105413c14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3185068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fc0f155828dc089a4bd869d594d3a42b36781c0149de9068d4445ebcbf1b38b`

```dockerfile
```

-	Layers:
	-	`sha256:226229d09f0539b6503216f59bcc021afcc112de577eab4a8cd6f2bd3a9a52e4`  
		Last Modified: Sat, 19 Dec 2026 03:22:00 GMT  
		Size: 3.2 MB (3167539 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:355678f3cf65549e182b460f343a0e77cb521b93de83b1be40956aee1dbeff83`  
		Last Modified: Sat, 19 Dec 2026 03:21:59 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:15885bd9f3378d8149a8a0f240fbc38e23aa7de561008014d1eb4f3855f0df84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273050080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:074d8b7473b7ef233631dbde10ae30f7b00f4d9644a43e024b22a1a1e1eeeafc`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:30:25 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-25-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:30:25 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:30:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 19 Dec 2026 03:30:25 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 19 Dec 2026 03:30:25 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:30:25 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 19 Dec 2026 03:30:25 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 19 Dec 2026 03:30:25 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 19 Dec 2026 03:30:25 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 19 Dec 2026 03:30:25 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:30:25 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 19 Dec 2026 03:30:25 GMT
ARG USER_HOME_DIR=/root
# Sat, 19 Dec 2026 03:30:25 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 19 Dec 2026 03:30:25 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 19 Dec 2026 03:30:25 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:819a2add78b060d1f007b51c6e576cdc40fc8b2320ac6dfd5f8a4a772f041d47`  
		Last Modified: Sat, 19 Dec 2026 03:31:34 GMT  
		Size: 233.4 MB (233363276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55f592460e54d18e216a2448e928c8daf72d7ee45cc36e38694b8c7bd885882c`  
		Last Modified: Sat, 19 Dec 2026 03:31:29 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e7f4145cf3c746e0b807906181614f321ffebcb9b59a47d22003a5af7477bb3`  
		Last Modified: Sat, 19 Dec 2026 03:31:29 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d15359dfe062202a2dad68b1450997bb41affacb0a20b12d51728dadf340091`  
		Last Modified: Sat, 19 Dec 2026 03:31:30 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:a3e325b4132d4ef5b9216073c3af08a8cb2239876cd0540b68dc514d4b538b21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3184917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e0b1b1c76a25add204e5b5ecadfb9864c80eead77dc8772fb6017f2a2b37f40`

```dockerfile
```

-	Layers:
	-	`sha256:c366a04280b4f6086ec75d978ec91f529f65e6893e3baedc7bb2405e99f0e374`  
		Last Modified: Sat, 19 Dec 2026 03:31:29 GMT  
		Size: 3.2 MB (3167219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1e46f70be8975b40655d5fbd5dc553becab2057a6a7715a2297b1ae90c73aa2`  
		Last Modified: Sat, 19 Dec 2026 03:31:29 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
