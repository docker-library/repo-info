## `maven:3-amazoncorretto-25-debian-trixie`

```console
$ docker pull maven@sha256:dd18a3c316b9397a55c925664148359d0435e9e6a341da49430df9dbda7966dd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:6ca0f37df22db19ac2a752584d95bf34d0fc3879cc7097b3f5b74ff19a5ce12f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.9 MB (277873735 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fffdf150b9a139d6e0e35535a62543d137cda70ed0d26e8f0ba481491bb4640b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:13:13 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-25-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:13:13 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:13:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 02:13:13 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:13:13 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:13 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:13 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:13:13 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:13:13 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:13:13 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:13:14 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:13:14 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:13:14 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:13:14 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:13:14 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f224bb022f78ac83d8b4a9aec354389be761f9620b783d1d914e742a8d804f3`  
		Last Modified: Thu, 17 Dec 2026 02:14:03 GMT  
		Size: 238.6 MB (238629040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ecc7591580816b65999e85b82770ee1e2e4eee1bb152ac57481ece5eff8f06d`  
		Last Modified: Thu, 17 Dec 2026 02:13:58 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7008b8ccca382cc017cb999c6168eb16f8a0a23afbd7032bd3c34427b67a6a8`  
		Last Modified: Thu, 17 Dec 2026 02:13:58 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:836dc92a79e932ee3acb09cd68edb72b50b2819bbcf36fa4ea4225e470f834c7`  
		Last Modified: Thu, 17 Dec 2026 02:13:58 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:dabc547acb17d3ac45e9d4b08560c173c4ce3ef65ed857e474bc4850d5195f26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3184960 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae19db96e56b542ffda137e9b68a0ea82275aad1152e5435f092f4a483238fe3`

```dockerfile
```

-	Layers:
	-	`sha256:15abd6d06bb2ae36724a4da91d1be29cfe7b7560ff53013ac08fd48593005113`  
		Last Modified: Thu, 17 Dec 2026 02:13:58 GMT  
		Size: 3.2 MB (3167431 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de1d85229c38e0b652c24d74e385a23db837fdc80e6fa4b60dcd9d4fc830d969`  
		Last Modified: Thu, 17 Dec 2026 02:13:58 GMT  
		Size: 17.5 KB (17529 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:ac9d9cea42b2ca3d5c7e095fe48d3cb59eb0447b1d3e705e760bc9c0cb3f3fb4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **276.3 MB (276303356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d081d5adf7918e1b60053cd06ae30c48ffc590248295eaae22b6187ae4065164`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 02:13:00 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-25-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:13:00 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 02:13:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 02:13:00 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:13:00 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:00 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:00 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:13:00 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:13:00 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:13:00 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:13:00 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:13:00 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:13:00 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:13:00 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:13:00 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1aa9e6cac13afb49f8bae6c287e679d2acc8382bf21b7f2ba5383cbdef2bfaef`  
		Last Modified: Thu, 17 Dec 2026 02:14:02 GMT  
		Size: 236.7 MB (236702809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61327e8c12d4eef08abe359e916b28a0eca81f2fd8b7f918a0236eef92210565`  
		Last Modified: Thu, 17 Dec 2026 02:13:58 GMT  
		Size: 9.4 MB (9401482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d35f63bf465a1e5e264e0825a4dd18afb7166047ccbe24865e12d4b3b4fde7a`  
		Last Modified: Thu, 17 Dec 2026 02:13:57 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce4bec2e90f073c5a075e89750c0ab4d319fbf33086ae2a01644f0ea42eac598`  
		Last Modified: Thu, 17 Dec 2026 02:13:57 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:3e847913b2edcd2c7231fa4635616140524c281a43a73136797f3b645d0f97ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3184809 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2daccef1b74bf7fef17d2ad4e36ff2867ace0f259333869be5312efdd07fa9b1`

```dockerfile
```

-	Layers:
	-	`sha256:f6c93767c10b16785ec248f06c8ca8c182756cf2f93c1aff413a1f4448a115ed`  
		Last Modified: Thu, 17 Dec 2026 02:13:57 GMT  
		Size: 3.2 MB (3167111 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:689768bd8fd29b1d2013272e0f93533b7ed94d47e215c75e8e2958e3dd5af061`  
		Last Modified: Thu, 17 Dec 2026 02:13:57 GMT  
		Size: 17.7 KB (17698 bytes)  
		MIME: application/vnd.in-toto+json
