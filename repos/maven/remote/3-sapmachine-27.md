## `maven:3-sapmachine-27`

```console
$ docker pull maven@sha256:7df431f927262a2079a33c2317ee2167873355981a43e43102d78faad8794e59
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `maven:3-sapmachine-27` - linux; amd64

```console
$ docker pull maven@sha256:bd5813f98b07e6cf45bf88deafbc4f18352ae92cb763d36006d9ffe575b94b54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **206.7 MB (206673833 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1621bbad3dc09292bdd198174a7c2e42625932d30e3af4dfd22f3628a0d8989a`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:22:57 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:57 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:39:45 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:39:45 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:39:45 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:45 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:45 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:39:45 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:39:45 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:39:45 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:39:45 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:39:45 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:39:45 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:39:45 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:39:45 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439394e1eb17e7b3ac31db69e946d776e0f99eed5006fbae7338a6327fb20fd`  
		Last Modified: Wed, 02 Dec 2026 05:23:14 GMT  
		Size: 142.1 MB (142099888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b9d1af0a2511e23dbfff88f998fb5e4f17b89a0fc11e9ca7d83fd120d6dec9c`  
		Last Modified: Wed, 02 Dec 2026 08:39:57 GMT  
		Size: 25.4 MB (25427845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c6de6c6a582a2812d42dba6c65aa7aa5d6f5dca4e6b70117d4ca3fcfa08dfa5`  
		Last Modified: Wed, 02 Dec 2026 08:39:56 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e62846f66c84b2c6ac8313af96e8432a2e2189b0dcecd16e47136565f0df069c`  
		Last Modified: Wed, 02 Dec 2026 08:39:56 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b66fa68ac77b6880f47b60cb23eae1102be10078d31f4ef1e1e0490722ebc627`  
		Last Modified: Wed, 02 Dec 2026 08:39:56 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:2b7f703d5eb002ef5a81016307879cefe5951955389d737b6d37a7ac551af7d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4259365 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a91642f080b3b329784afb1024c982de16cb8b79d9a8709052ddbd7b5f4029dc`

```dockerfile
```

-	Layers:
	-	`sha256:4213c7ac1437b77cf59251f47686d2dd6aeb62b393642b4d29a2e390ab0c81a9`  
		Last Modified: Wed, 02 Dec 2026 08:39:56 GMT  
		Size: 4.2 MB (4243454 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f2e3dbcb4ba25f43521b8f0876e1e49125366b3e9a4a1a2f06246b7df32e539f`  
		Last Modified: Wed, 02 Dec 2026 08:39:56 GMT  
		Size: 15.9 KB (15911 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-27` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:d9d53c6ed2a1ff3b8a058310343a5ece326495f9fbe0df1bfe0e6e45c8eafb0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.9 MB (204858717 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:759f5497567ca0c88fbac8b6929350b7894e9021f1a1df568fcf63703a734aaf`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:22:59 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:59 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:45:09 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:45:09 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:45:09 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:45:09 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:45:09 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:45:09 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:45:09 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:45:09 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:45:09 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:45:09 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:45:09 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:45:09 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:45:09 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d08dc21a1fd3b34837ee88d2158aba0005df8111a7f5897843c9101f599fd13`  
		Last Modified: Wed, 02 Dec 2026 05:23:18 GMT  
		Size: 141.0 MB (141043458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84313a75cfe978a3ee9d18bd8cdfa964881901294977db53977c29ba9a76ca07`  
		Last Modified: Wed, 02 Dec 2026 08:45:22 GMT  
		Size: 25.5 MB (25498601 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:980f13a849d1cac0cd6cd7601a69963f3282e00b4e25e01697ef3443a62bb334`  
		Last Modified: Wed, 02 Dec 2026 08:45:21 GMT  
		Size: 9.4 MB (9351280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8116557811795ec4f547b7f4b24b757eedf63330bf42ec4fedf0a853f20d5f1`  
		Last Modified: Wed, 02 Dec 2026 08:45:21 GMT  
		Size: 845.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d00550cff3748e9ca32312d4e7e88c18b6a569f253937d16af91892455fe639b`  
		Last Modified: Wed, 02 Dec 2026 08:45:21 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:ad9d540a34651a166dad221c3bba16d601e54557ffd5ec1ce06c8878c8c84e5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4266113 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb986bd148424f9cc78078193066d1c994e9e4872d60518a634fd67a4af4c642`

```dockerfile
```

-	Layers:
	-	`sha256:533b4368342ec6bb038dbb0932dc53668eda7af767f950feb7f4f949133478b9`  
		Last Modified: Wed, 02 Dec 2026 08:45:21 GMT  
		Size: 4.3 MB (4250021 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a2a9a0eac0618cb44d18b94e7710dc7e103c847ee1d86a10f028264f4ac52b4`  
		Last Modified: Wed, 02 Dec 2026 08:45:21 GMT  
		Size: 16.1 KB (16092 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-27` - linux; ppc64le

```console
$ docker pull maven@sha256:469beceb1c62138c5cb160791d7737944631a2115c6361e933efe37eba033cb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.7 MB (212662405 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3adbc246ee6e37aa665e62300b1042362a3996f4c31c9b30783272e84030cabe`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Tue, 10 Nov 2026 18:32:30 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:32:30 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:32:30 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:32:33 GMT
ADD file:9fc87f5d4993c1f29848a41be6f1c74d6ab81fed009749aa0f9d0206b6b19eb0 in / 
# Tue, 10 Nov 2026 18:32:34 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 04:18:41 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:18:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Fri, 20 Nov 2026 04:18:41 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 02:22:01 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 02:22:01 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Tue, 01 Dec 2026 02:22:01 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Tue, 01 Dec 2026 02:22:01 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Tue, 01 Dec 2026 02:22:01 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Tue, 01 Dec 2026 02:22:01 GMT
ENV MAVEN_HOME=/usr/share/maven
# Tue, 01 Dec 2026 02:22:01 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Tue, 01 Dec 2026 02:22:02 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Tue, 01 Dec 2026 02:22:02 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Tue, 01 Dec 2026 02:22:02 GMT
ARG USER_HOME_DIR=/root
# Tue, 01 Dec 2026 02:22:02 GMT
ENV MAVEN_CONFIG=/root/.m2
# Tue, 01 Dec 2026 02:22:02 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Tue, 01 Dec 2026 02:22:02 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6c769a4f95bc536aae313c2bf7fcbf46e8cc18ed65fefad2a8ccfc1b5b7a63b4`  
		Last Modified: Tue, 10 Nov 2026 20:09:39 GMT  
		Size: 34.4 MB (34406239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b67c93ba123e6aec0f3aa188c5d7d50c66c3a3f8b8bfb2002919779e682044b`  
		Last Modified: Fri, 20 Nov 2026 04:19:27 GMT  
		Size: 139.0 MB (138952385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50804e7c845c974bdb8d1276a79b1e5ea036fae564c5fe22b401434bb6f0a20b`  
		Last Modified: Tue, 01 Dec 2026 02:22:37 GMT  
		Size: 30.0 MB (29951486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37711373c9e522ca777de0cab8a3d006105044c30dff43f08df7c2d6023cfe81`  
		Last Modified: Tue, 01 Dec 2026 02:22:36 GMT  
		Size: 9.4 MB (9351288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9083b168a068eaf9db81b896f9c739329b910ab7164256ea7254ebffa25d75b0`  
		Last Modified: Tue, 01 Dec 2026 02:22:36 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e3129d03163b05e97a38acd9ea4583c59c42ef6e5eefb4a2b74cad008c8b802`  
		Last Modified: Tue, 01 Dec 2026 02:22:36 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:9216b3d3f2a4ce381c38ee92d6b06dd9c376296b11cdcea6ed3f8b6fd4f4febf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4261174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5f2d3bea754d6c0ceb4c52bb78d8f392c7f6dd1e347e7ca0938ca017379ced1`

```dockerfile
```

-	Layers:
	-	`sha256:c1653a252287aacacaeb35e53eb4a4bcc1ba32713161d65955231a9fd816dec2`  
		Last Modified: Tue, 01 Dec 2026 02:22:36 GMT  
		Size: 4.2 MB (4245189 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6ac34e466d8aaa1cdcc96c2e103289fdc38f40cf9a81b88ff6ebf49c73ad1a0`  
		Last Modified: Tue, 01 Dec 2026 02:22:36 GMT  
		Size: 16.0 KB (15985 bytes)  
		MIME: application/vnd.in-toto+json
