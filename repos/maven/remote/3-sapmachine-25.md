## `maven:3-sapmachine-25`

```console
$ docker pull maven@sha256:0ecfa38bfbe5defc95108fccc2da08cc1d8778b98422a8be3e804c04c807c13a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `maven:3-sapmachine-25` - linux; amd64

```console
$ docker pull maven@sha256:30b88bbde92aa0bd6b056b21519e490f4328e7f7536e5d54a6d91321bb92524b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.8 MB (205847022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9532ec1fa298387565204a539129f64316542f712e557be1c8f711cc4ebc9d61`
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
# Wed, 16 Dec 2026 02:59:51 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:59:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 02:59:51 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 06:17:46 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:17:46 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:17:46 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:46 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:46 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:17:46 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:17:46 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:17:46 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:17:46 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:17:46 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:17:46 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:17:46 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:17:46 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666ca8719cb8009ae3e4a0ec0bd25656fbafbf3c89beb7684f11d9b61f042f4a`  
		Last Modified: Wed, 16 Dec 2026 03:00:37 GMT  
		Size: 138.8 MB (138832483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1c1ec1bebf1ab2fea596d398b1f6bdf8afe749cd74aef8f986050363e393832`  
		Last Modified: Wed, 16 Dec 2026 06:18:27 GMT  
		Size: 27.9 MB (27866424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27ef17d935c1c756b2268c4775b6afcc363c91224b5ef256092298360c3e12b0`  
		Last Modified: Wed, 16 Dec 2026 06:18:27 GMT  
		Size: 9.4 MB (9351285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e18ec819706740a89bb8f3ba119da4132ce16377d9d3eb2797e8567722d8dd1c`  
		Last Modified: Wed, 16 Dec 2026 06:18:26 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f650c8665bd5ec391f4c248ff38168b034cc24ccfd0556a87ee012f42a1d2942`  
		Last Modified: Wed, 16 Dec 2026 06:18:26 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-25` - unknown; unknown

```console
$ docker pull maven@sha256:4c085043ef46faeefd8e2bc3661085a4f631ed1b6b49c3d99907e66c6bdf709e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4316697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b4502fdc9d8266043877a16ee3a154c43d8bf438792853a1e7470adbc7bbc99`

```dockerfile
```

-	Layers:
	-	`sha256:923d8e58869401a45fe821d05c6ffc8250fd7283367fa12251fb8bd524180369`  
		Last Modified: Wed, 16 Dec 2026 06:18:27 GMT  
		Size: 4.3 MB (4302030 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f40093a7345e5eb41a50ab912f72518957a76e4f1b723b61e38c22b245749d0`  
		Last Modified: Wed, 16 Dec 2026 06:18:26 GMT  
		Size: 14.7 KB (14667 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-25` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:54dc9a73529f29a1d833cc325db0e7e4f1c2013aa1a39cfa86307c5b1b7f81bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.0 MB (204036864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bc55ef9983bfeced13582eb21df6f27a3b169ccf34509825d2b235a5b3e7d1f`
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
# Wed, 16 Dec 2026 03:12:41 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:12:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:12:41 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 06:18:02 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:18:02 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:18:02 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:18:02 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:18:02 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:18:02 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:18:02 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:18:02 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:18:02 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:18:02 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:18:02 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:18:02 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:18:02 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8d31b4ec6185091571f3b388cb441083c5be6d8b203c15a7dba56f50e26b46c`  
		Last Modified: Wed, 16 Dec 2026 03:13:29 GMT  
		Size: 137.8 MB (137813270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed6ef6b5008f71aa9d2eb17f9b73f67399855075492f4691b830c2f3796de4c9`  
		Last Modified: Wed, 16 Dec 2026 06:18:44 GMT  
		Size: 27.9 MB (27903608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:597c7d5f66906348cc05bfda068f21c4d7dcd61505eb77c2c893527b4450f67c`  
		Last Modified: Wed, 16 Dec 2026 06:18:43 GMT  
		Size: 9.4 MB (9351267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ed7af80fbbacb348f307e27d91e75452944c44165644c061bf92cdbba99355b`  
		Last Modified: Wed, 16 Dec 2026 06:18:43 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8f21ee38d235f7b636b604a066fb2cb223ba8bf1ab4490648698ae35885d940`  
		Last Modified: Wed, 16 Dec 2026 06:18:42 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-25` - unknown; unknown

```console
$ docker pull maven@sha256:e896af1480e8f15df3460ff54a4ecc8f996ec76bdb6e7d0943953a6cac12c57e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4323349 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb572957cbc1b35d5e01d900876e99e7e68b1a3f363197bbe693b5f9ceb27dcd`

```dockerfile
```

-	Layers:
	-	`sha256:37a8f33a23780cd6135361d39fe4476ff6a08c2f394e273e61b23fd16ee0128c`  
		Last Modified: Wed, 16 Dec 2026 06:18:43 GMT  
		Size: 4.3 MB (4308549 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7e2036cfdeacf173e1b54f4a54ab98be21097d1a42b52cbc40141b4a3c6b910`  
		Last Modified: Wed, 16 Dec 2026 06:18:43 GMT  
		Size: 14.8 KB (14800 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-25` - linux; ppc64le

```console
$ docker pull maven@sha256:b94bab9451f23d4eef41ec072a36d55dc7337525870b9680001f7d15005d7f26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **213.0 MB (213015463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c0f7b8409fc7747c2972572731a5064ff6a7603f6a45b8fb141d73c7385f795`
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
# Wed, 16 Dec 2026 06:46:59 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:46:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 06:46:59 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 15:26:07 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 15:26:07 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 15:26:07 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 15:26:07 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 15:26:07 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 15:26:07 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 15:26:07 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 15:26:08 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 15:26:08 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 15:26:08 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 15:26:08 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 15:26:08 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 15:26:08 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9528e8ce97431c4f59ddd6b1ebed43ac02a211458e6e009b4491f2abf0ca185`  
		Last Modified: Wed, 16 Dec 2026 06:48:28 GMT  
		Size: 136.7 MB (136690497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb50c1456895c7e55ade1062069552947a941332f7abdf44fcb898fe4afc7f83`  
		Last Modified: Wed, 16 Dec 2026 15:27:47 GMT  
		Size: 32.6 MB (32561915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecc67475cb744e365b85a4bd0a6deeb16ef54bbf306a76810ab723c87c067a32`  
		Last Modified: Wed, 16 Dec 2026 15:27:46 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edf4f3cd9c50af4fc1ebc15aec02d3de4c41bb8e4c4676802941a353ed8f32b9`  
		Last Modified: Wed, 16 Dec 2026 15:27:46 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3791eb5b8b83fe5553fbab4763cb1b05dad6c3cfef0009a6d2759c56072faa9e`  
		Last Modified: Wed, 16 Dec 2026 15:27:46 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-25` - unknown; unknown

```console
$ docker pull maven@sha256:5a938f453732acb4098bf5734b3ee7cde7fb00888999da44ead65cadc69d524a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4318078 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:648377b075ab1fb2966f00360447c3e971231025167e6cc517da513c06523804`

```dockerfile
```

-	Layers:
	-	`sha256:00bb2131f17eaa816cfca74cf075ec4e7231f86e7e53780baa71254217479738`  
		Last Modified: Wed, 16 Dec 2026 15:27:46 GMT  
		Size: 4.3 MB (4303361 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dbd71ac5cecb75c764c36ac0cf818c4a1c960b8efb830192d60fa4ef3b09337b`  
		Last Modified: Wed, 16 Dec 2026 15:27:45 GMT  
		Size: 14.7 KB (14717 bytes)  
		MIME: application/vnd.in-toto+json
