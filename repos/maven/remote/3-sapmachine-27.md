## `maven:3-sapmachine-27`

```console
$ docker pull maven@sha256:0d9c5f20b2be17f109943d3ee45e01181ecab4d79234d342c43e15de143177f4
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
$ docker pull maven@sha256:946819a079c0842c81167f57fecc1073bb88b902161bdb64b39f90008cba0197
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **206.8 MB (206762700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17e2be9f0b1b7c387bda0fae32b8cdc2ff4c6935027074a42ff15dfcde2563e5`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:58:25 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:58:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 02:58:25 GMT
CMD ["jshell"]
# Thu, 17 Dec 2026 02:15:24 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:15:24 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:15:24 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:24 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:24 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:15:24 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:15:24 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:15:24 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:15:24 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:15:24 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:15:24 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:15:24 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:15:24 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03b7b4a81f0a202761cb73be5d277f59685f8ee14c96c47c77f90837776fad17`  
		Last Modified: Wed, 16 Dec 2026 02:59:07 GMT  
		Size: 139.7 MB (139697914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abed8247e61dd5f09cd5e4cdbff431345de859f5d87a4d8885b590216feecd11`  
		Last Modified: Thu, 17 Dec 2026 02:16:15 GMT  
		Size: 27.9 MB (27866450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3b9c5eecbfbfba1fa4163130adb3884a3d81d081ad8c17a0650084e2360e290`  
		Last Modified: Thu, 17 Dec 2026 02:16:15 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea9cde342f1acb5eca32cd3332aa6054c610cb175a96ff3844806c47f8d65408`  
		Last Modified: Thu, 17 Dec 2026 02:16:14 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b5e9c2aa1b07bd4d9a3604161344b90d689de8d7ab4712fefb168d1da15380b`  
		Last Modified: Thu, 17 Dec 2026 02:16:14 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:8e071b4cbb0c8ecc340880125e01d1125ae9d6de444a833abe2620399cc3e69f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4316025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e8ce4eaf982eaf7b073786c239ac7787bf9bc7d53013bc7d75d2491f464f8dc`

```dockerfile
```

-	Layers:
	-	`sha256:cfdeafc9a9eea510681a482b6c5befb8467ab31dde8c29dc72e135196b0aff59`  
		Last Modified: Thu, 17 Dec 2026 02:16:14 GMT  
		Size: 4.3 MB (4300115 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44b59f3be12c7f13b6bf4fc2ca02f748833b22679e2876c33215a1f108e07ef5`  
		Last Modified: Thu, 17 Dec 2026 02:16:14 GMT  
		Size: 15.9 KB (15910 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-27` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:e0f9c6f2e54076a9d23b624b9211b0520fb2135b82f72d970dc0a07b3dbd5190
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.1 MB (205061848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b34e90bda9d0fc093e91b91432ae68f6854a44b00e93dcc202c876e188fcb72`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:10:25 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:25 GMT
CMD ["jshell"]
# Thu, 17 Dec 2026 02:15:18 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:15:18 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:15:18 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:18 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:18 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:15:18 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:15:18 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:15:18 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:15:18 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:15:18 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:15:18 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:15:18 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:15:18 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00d4dcda055fd4dc03932ec7a846fc1d0828c41a8d432cffeefafec7f142e392`  
		Last Modified: Wed, 16 Dec 2026 03:11:13 GMT  
		Size: 138.8 MB (138788125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b98c055b803361711402e124ca2bfa6b7c1412db79f124331eb9ac8f179f374`  
		Last Modified: Thu, 17 Dec 2026 02:16:10 GMT  
		Size: 27.9 MB (27903493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2c654dcf78a7db71c51ea06817133c982fcd5da07c8001d5080159df1548572`  
		Last Modified: Thu, 17 Dec 2026 02:16:10 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90f68009b5d27cb1b73749f8252623e1a0c9c7bad718c11b8d1091d2d5929fe2`  
		Last Modified: Thu, 17 Dec 2026 02:16:09 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02c3dd3790ecb12c1ba5020cdf1ebef30a457a0ea8a98823268bd2a0cc2577b2`  
		Last Modified: Thu, 17 Dec 2026 02:16:09 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:d9948f6b87e210ca08a6397e727641f54bfaae169171c424d9b93c411476992b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4322773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87ccd241cce021bbb3df90db9f53609ef94534abd1a7b2acbe359fdd9c042d82`

```dockerfile
```

-	Layers:
	-	`sha256:b4a758489c69072b8aa129054d86472f2ca128740984194c400e7eb1f5de4e74`  
		Last Modified: Thu, 17 Dec 2026 02:16:09 GMT  
		Size: 4.3 MB (4306682 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ecc946d7aa62f4fb46ecb8016dbc0177d84ced051cae90297afd7d1b07868eab`  
		Last Modified: Thu, 17 Dec 2026 02:16:09 GMT  
		Size: 16.1 KB (16091 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-27` - linux; ppc64le

```console
$ docker pull maven@sha256:26aaf7fcba84da0736894015eca51e0a2b957448f620e84ed77d8c59251f6b8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.3 MB (215325916 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7675507446698c8fd8e7c975fc9d5dae00acf3e11451836e000813d1bc45240c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 06:38:12 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:38:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 06:38:12 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 15:28:30 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:28:24 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:28:24 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:28:24 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:28:24 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:28:24 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:28:24 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:28:25 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:28:26 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:28:26 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:28:26 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:28:26 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:28:26 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b652b7eb3f506a574d7fff3ce18c49af17af74243b2cf1f2852fc57858cff8`  
		Last Modified: Wed, 16 Dec 2026 06:39:28 GMT  
		Size: 139.0 MB (138950696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfaef6985188f92c1150ffcbf9b52a2213293afc4cb9b492e5c2173b357944f7`  
		Last Modified: Wed, 16 Dec 2026 15:30:01 GMT  
		Size: 32.6 MB (32561939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6212f268139d66f2514d1fe2f12aaffc68e244d7e5e0199addb149326949e498`  
		Last Modified: Thu, 17 Dec 2026 02:29:40 GMT  
		Size: 9.4 MB (9401479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8615e21c75d3bf17999c3e3232aa984eb9dfc4048610f1a705507a02fc658c2e`  
		Last Modified: Thu, 17 Dec 2026 02:29:40 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ded55263169797d659d88753b2d20e789a34abc475a86abacf2e2047c2f1b2c`  
		Last Modified: Thu, 17 Dec 2026 02:29:40 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:1bad074fff1b640439d8e261113b4a6f1f50877dad08b646f9ad402f8136fb01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4317455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82ef565f51a39b202f633c22b7024c0b6f91098caa09a5cdb450302a2d925ceb`

```dockerfile
```

-	Layers:
	-	`sha256:e4d2bcc4980964626349d7985c459092f5d4f3294624b8268560ed9587de9a30`  
		Last Modified: Thu, 17 Dec 2026 02:29:40 GMT  
		Size: 4.3 MB (4301470 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5fe21ce5875ef5853ddba4a5a8cdf1d1175f9fcaa332e1888850954f99f3620`  
		Last Modified: Thu, 17 Dec 2026 02:29:40 GMT  
		Size: 16.0 KB (15985 bytes)  
		MIME: application/vnd.in-toto+json
