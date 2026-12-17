## `maven:3-sapmachine-25`

```console
$ docker pull maven@sha256:bf35e6ecfca36597152f4100ce4c3bc00ff68bf5508ac0918d0f084704e4850a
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
$ docker pull maven@sha256:a5c03a9e0d7ae06f3dcc1d95d0a1debb880a04c09d006db6ec142cb574e1c06a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.9 MB (205897260 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8a63b11bc5d9023bc74e7f51a9101d43165061d7d47c9eeddd4579b2d7dac52`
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
# Thu, 17 Dec 2026 02:15:03 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:15:03 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:15:03 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:03 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:03 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:15:03 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:15:03 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:15:03 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:15:03 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:15:03 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:15:03 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:15:03 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:15:03 GMT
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
	-	`sha256:107ba143997aa2fc7fcff376f54fde124835558be93cfc741946813dfbbcbc61`  
		Last Modified: Thu, 17 Dec 2026 02:16:06 GMT  
		Size: 27.9 MB (27866429 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4d1a56a573c1fdc20cf1d79c4358b4669295089723ff98ef197d1830c093f22`  
		Last Modified: Thu, 17 Dec 2026 02:16:06 GMT  
		Size: 9.4 MB (9401495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:532ed3b9b2570a02377529b625db6806a23ec67e0761f1701b47f74ef46225d0`  
		Last Modified: Thu, 17 Dec 2026 02:16:05 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97134e9c36ae67c34833b39ecc23c538cc05bb29857489cd8ca20d2d83e823bd`  
		Last Modified: Thu, 17 Dec 2026 02:16:05 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-25` - unknown; unknown

```console
$ docker pull maven@sha256:7985df80e313d6d74cb5b7f41cddea3000fb3803efbf01aa40d0b3e15eb6702f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4316709 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dca775fc3d5f4d967cc5a6491cced3618971fa1f928b3dff7d51827ad5639e6e`

```dockerfile
```

-	Layers:
	-	`sha256:2578dd5846d4bd20b2bced4b9aacfe666dcc5dd9e278b068eb17de37329a179c`  
		Last Modified: Thu, 17 Dec 2026 02:16:06 GMT  
		Size: 4.3 MB (4302042 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2555e4c848bb034be30f6e73d33ab1e03305c29da4cfd4e01373ade53e72dd04`  
		Last Modified: Thu, 17 Dec 2026 02:16:05 GMT  
		Size: 14.7 KB (14667 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-25` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:53c59be65fed1eff3a3014281cf5b39675950ddde4dddc595c7c83d4d050a774
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.1 MB (204087036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:515183794f78be0ea836bbf5edc3699a9000db40dab8c775d76c5c1d1a442053`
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
# Thu, 17 Dec 2026 02:15:10 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:15:10 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:15:10 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:10 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:10 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:15:10 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:15:10 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:15:10 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:15:10 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:15:10 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:15:10 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:15:10 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:15:10 GMT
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
	-	`sha256:253a96919a0867505b3541b04437a15978ffc48ba6814363c5d551c742c1df70`  
		Last Modified: Thu, 17 Dec 2026 02:16:10 GMT  
		Size: 27.9 MB (27903535 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa9da14609b4162e23875cacd4309709a71404119efec9024900c328d43da5f2`  
		Last Modified: Thu, 17 Dec 2026 02:16:09 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ac9908eb6fc047175f6501c8869fcd8b7a5c182e45c5028ae08d715a16badcf`  
		Last Modified: Thu, 17 Dec 2026 02:16:09 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:998d5e281d13502fd6df1acc24c5d2def073a88ad9d34be5f6ef04d66c12a9b1`  
		Last Modified: Thu, 17 Dec 2026 02:16:09 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-25` - unknown; unknown

```console
$ docker pull maven@sha256:f4caa62a349e23de476011c03d33bf1e2f69698d0e8622a923a24951d231e5fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4323361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5edbe4f959f8d3126f0a9123df29c299c59e6f4ee2ce5746440ea2f49b8c096b`

```dockerfile
```

-	Layers:
	-	`sha256:cc2b8033b90e89d819305382178317ec59b560be05fc6bd50ca0258c2e3f6b89`  
		Last Modified: Thu, 17 Dec 2026 02:16:09 GMT  
		Size: 4.3 MB (4308561 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef374bf292fb3b1ac5d53be580de491f02014ef1ac461a2df492ec9c72a11ae8`  
		Last Modified: Thu, 17 Dec 2026 02:16:08 GMT  
		Size: 14.8 KB (14800 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-25` - linux; ppc64le

```console
$ docker pull maven@sha256:c71a11f9ce61e40cb3047f82a7c9dc9249a6d62797ffc456a1461db833521878
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **213.1 MB (213065691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8206c40e97580036cbadc16e36c2cb15a3f165bfdf7e734ab5ea02539100984`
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
# Thu, 17 Dec 2026 02:25:33 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:25:33 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:25:33 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:25:33 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:25:33 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:25:33 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:25:34 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:25:34 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:25:34 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:25:34 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:25:34 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:25:34 GMT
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
	-	`sha256:dade6cb0b73aeaefa7b75d9c854fa87f2a14ea6a0b5c47e22c0efc4085422ab0`  
		Last Modified: Thu, 17 Dec 2026 02:27:59 GMT  
		Size: 9.4 MB (9401480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b41a6696f901713013c81129de835c6452a8d800353fd9e5b06609f54c10172`  
		Last Modified: Thu, 17 Dec 2026 02:27:59 GMT  
		Size: 872.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6c30d5babf0de323be719cbdcbd86963037904fadf0dff70a8c3409e4108499`  
		Last Modified: Thu, 17 Dec 2026 02:27:59 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-25` - unknown; unknown

```console
$ docker pull maven@sha256:c06e7bbed280ea3b379974e0b0febfd49c32d436ff96bddc0028ac508b5349b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4318090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e50dc174e385a7131d7a24c6a0d1fd1f69904db5b04d2e000a94ffff20ed74bb`

```dockerfile
```

-	Layers:
	-	`sha256:3db047ac4b403e8af153169a57f9f3ed888a6ac8d831cac337904ee0d146de22`  
		Last Modified: Thu, 17 Dec 2026 02:27:59 GMT  
		Size: 4.3 MB (4303373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0365980c9f026c7ac4ccde1e38e00e646dd8084ad43756b203751b519db4d4f6`  
		Last Modified: Thu, 17 Dec 2026 02:27:59 GMT  
		Size: 14.7 KB (14717 bytes)  
		MIME: application/vnd.in-toto+json
