## `maven:3-amazoncorretto-8-debian-trixie`

```console
$ docker pull maven@sha256:59a87e8b0fe1b07cf836b84dbf1d2d638f2fbc06500ca5c17ca52cdb1f392681
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-debian-trixie` - linux; amd64

```console
$ docker pull maven@sha256:bcad0cbaefa22e3046d01d715c51d96589cf90321f1bd2aaef68d88de1881cda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.8 MB (148825613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b748b1e24b0aba58b9a13121d47602e0f60c1c34f171e013baa50f42ff5ccdda`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:39:14 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-1.8.0-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:39:14 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:39:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
# Wed, 02 Dec 2026 08:39:14 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:39:14 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:14 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:14 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:39:14 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:39:14 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:39:14 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:39:14 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:39:14 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:39:14 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:39:14 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:39:14 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:170cf83fb390aff0be46560ffb7f4bb0d092f443f4c6a3d8f4e0eb0b31770f5e`  
		Last Modified: Wed, 02 Dec 2026 08:39:31 GMT  
		Size: 109.6 MB (109631156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4d56a870139235655fa3229252aa44f9f009562e4c0375753e34e0e3485de05`  
		Last Modified: Wed, 02 Dec 2026 08:39:28 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e610354895fd07174061a3b705630a9bc3ab45487e04fd2e2e80cecc94ef9c6e`  
		Last Modified: Wed, 02 Dec 2026 08:39:28 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0f0bcc37d7ab29ee26b766b8eda60cb98850281dc0184469be1cbcf0c62d755`  
		Last Modified: Wed, 02 Dec 2026 08:39:28 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:52d49ecc2bd32ca071cbcfe3cc9706454b448e8ef9b70b636499b9c789c3d248
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2985665 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abea1135f37346955c33043526e8b96d0e12e4a016540901a8215fde5b2341b2`

```dockerfile
```

-	Layers:
	-	`sha256:75dde7906c0bd5d68e210057501badfe760aa40f3197beeb4a4da6eb58e1d73d`  
		Last Modified: Wed, 02 Dec 2026 08:39:28 GMT  
		Size: 3.0 MB (2968128 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0476330d9c653f75117dda9658c28ae2d11d0ed3fcbbc4a86fed0b3a2d432865`  
		Last Modified: Wed, 02 Dec 2026 08:39:28 GMT  
		Size: 17.5 KB (17537 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-debian-trixie` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:1b54cff0080d460efd1144d780c3c63a0f0838551f3cd10712b4b895c6c34387
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.0 MB (148977262 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abd53ddff84a5625beb32e043fd7358718f144478dcc4e684c6019cb47da1639`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:44:39 GMT
RUN apt-get update   && apt-get install -y curl gnupg openssh-client   && export GNUPGHOME="$(mktemp -d)"   && curl -fL https://apt.corretto.aws/corretto.key -o corretto.key   && echo '6db32832d82839d368181ae730df7d642b0bff161277f0ab6023359d347cca6b *corretto.key' | sha256sum -c -   && gpg --batch --import corretto.key   && rm corretto.key   && gpg --batch --export '6DC3636DAE534049C8B94623A122542AB04F24E3' > /usr/share/keyrings/corretto.gpg   && unset GNUPGHOME   && echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" > /etc/apt/sources.list.d/corretto.list   && apt-get update   && apt-get remove --purge --autoremove -y curl gnupg   && apt-get install -y java-1.8.0-amazon-corretto-jdk   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:44:40 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 08:44:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
# Wed, 02 Dec 2026 08:44:40 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:44:40 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:40 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:40 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:44:40 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:44:40 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:44:40 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:44:40 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:44:40 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:44:40 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:44:40 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:44:40 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48616fe415c6647688a1e7b6bcdf6b433bda718a34e4983ba6290616cb634f8b`  
		Last Modified: Wed, 02 Dec 2026 08:44:56 GMT  
		Size: 109.4 MB (109426947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b1c5df1dcc14f53ca6bfc96089b14bd8de3b967ee3a5492bbea086bca6e59c6`  
		Last Modified: Wed, 02 Dec 2026 08:44:53 GMT  
		Size: 9.4 MB (9351282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c30d5ea2c23e85693c1160a1f446936e01db1b8a482d19703fdd1e7a07245d53`  
		Last Modified: Wed, 02 Dec 2026 08:44:53 GMT  
		Size: 846.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:579e5b1f9ad86f72e01985d53a4ac2d96ebfbb8b8a35e55e3a8f45631802e9b6`  
		Last Modified: Wed, 02 Dec 2026 08:44:53 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-debian-trixie` - unknown; unknown

```console
$ docker pull maven@sha256:8ed2cdee0e588bd8672ee75980014d7368df22f33a2a618f6cb155ca8948aae4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2986205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc2e78077b100c74ccfca25fece560b3f9fe22e3ac97f9aeaf53eb52ae131258`

```dockerfile
```

-	Layers:
	-	`sha256:73647e423413aa7b5ad62d1b3314b0ada4bbacaf51fde34f178396b21e89b8af`  
		Last Modified: Wed, 02 Dec 2026 08:44:53 GMT  
		Size: 3.0 MB (2968500 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7387c8fb2b3e5031af2920bf5f629151470dc5a3d9980469a7ea0bb1f1abc63a`  
		Last Modified: Wed, 02 Dec 2026 08:44:53 GMT  
		Size: 17.7 KB (17705 bytes)  
		MIME: application/vnd.in-toto+json
