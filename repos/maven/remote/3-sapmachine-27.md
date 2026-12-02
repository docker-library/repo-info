## `maven:3-sapmachine-27`

```console
$ docker pull maven@sha256:b82cad981f39ae5b28da40d0c9c5858e8ac8b2a6e42c2974ca410cbe4d7356ca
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
$ docker pull maven@sha256:940a2d7a69cd427c3368da4c62ef3569224c625a591a7fb1088c318bf3a98614
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.4 MB (215379626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce561d4f53a170e04845540861ec4647cec3a9f5c18d2063b864949de486fff9`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 06:27:46 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:27:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 06:27:46 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 12:27:17 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 12:27:18 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 12:27:18 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:27:18 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:27:18 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 12:27:18 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 12:27:18 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 12:27:19 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 12:27:19 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 12:27:19 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 12:27:19 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 12:27:19 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 12:27:19 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7423bb2d4bde2a21dc619139c59223bf89c42d97e1773008cc4bc93712405d03`  
		Last Modified: Wed, 02 Dec 2026 06:28:28 GMT  
		Size: 141.6 MB (141643758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e64c97deba9c5c28c0fa8d72fa2c90019e7b7c25a6e4c45f6352780ef1ad6d57`  
		Last Modified: Wed, 02 Dec 2026 12:27:59 GMT  
		Size: 30.0 MB (29973807 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fed7256ecde2ab70b90809b6e3edb1dd6663044efb717c52126e4683b87cf41`  
		Last Modified: Wed, 02 Dec 2026 12:27:59 GMT  
		Size: 9.4 MB (9351272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f75feec893f25135ab42f0790bae13dfc262c1a18004c57809bd9c536efc0f0`  
		Last Modified: Wed, 02 Dec 2026 12:27:58 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d0a28f93217d86dc74ed4e451130d20dd57356272091c5848a2718d6148940`  
		Last Modified: Wed, 02 Dec 2026 12:27:58 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:771a57d1201a78b86d578910eec2f831237a057745eed17e636a0ec01d30707f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4261208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:965d0c18ac2babeb2c7c02421e379ff5896cfd5280fb39206f8bf769f4f2f2d5`

```dockerfile
```

-	Layers:
	-	`sha256:6ffb07562abc648732291f89d7f384565fc5cdb85139fa4039f7ad03d87eed27`  
		Last Modified: Wed, 02 Dec 2026 12:27:58 GMT  
		Size: 4.2 MB (4245223 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05644c593798d0c6976a2a2cdabad71ec74c39630ca9a4fa8c6c434e5d07667c`  
		Last Modified: Wed, 02 Dec 2026 12:27:58 GMT  
		Size: 16.0 KB (15985 bytes)  
		MIME: application/vnd.in-toto+json
