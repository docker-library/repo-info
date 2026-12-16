## `maven:3-sapmachine-21`

```console
$ docker pull maven@sha256:a0dccd23dc654c1567759d2264133b11ec7c92c6aed9ec649dc6ee6ef59bd9c6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `maven:3-sapmachine-21` - linux; amd64

```console
$ docker pull maven@sha256:6c5fe9a66a65d03ae22a14851062b983db8e3acbd3c7571e2ceaff3051bac0c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **287.5 MB (287497821 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e63505b95d1ee4b6ea0e9f9c01ee021a93fc34c242b96c02d711335bba49f9e5`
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
# Wed, 16 Dec 2026 03:01:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:01:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:01:04 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 06:17:24 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:17:24 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:17:24 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:24 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:24 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:17:24 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:17:24 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:17:24 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:17:24 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:17:24 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:17:24 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:17:24 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:17:24 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ebf7f9d5c57fe17f09dd9ef4f1269cffdc348439a1b06b9ac0944bb2c864c4b`  
		Last Modified: Wed, 16 Dec 2026 03:01:53 GMT  
		Size: 220.5 MB (220483396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:784e5ac29d1d2a1456efeec8c3e94a2fdbc526d0c5cd11cbf0973a6c37a7c318`  
		Last Modified: Wed, 16 Dec 2026 06:18:06 GMT  
		Size: 27.9 MB (27866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d8ab9bbb5244420801cb9d857eea351b5bdef33df5e78456d8e93ad01862120`  
		Last Modified: Wed, 16 Dec 2026 06:18:06 GMT  
		Size: 9.4 MB (9351285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6835255a15608649875fcc0212e6d98ff0687101b86a8a973a15c78715b9992c`  
		Last Modified: Wed, 16 Dec 2026 06:18:05 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0536fae6e92b873e8bb3979b926cfd1989af5f2f1c11da010d2d63b149f2eca`  
		Last Modified: Wed, 16 Dec 2026 06:18:05 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-21` - unknown; unknown

```console
$ docker pull maven@sha256:3a25f8a14be1980cd77cfe9352a2fcf22104e0127243b51be02677f2d3756ba2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4372450 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cffc1fd3616fc407e1715968464d1cc1e85c8f95f820dc1bd037c1bb58aef8aa`

```dockerfile
```

-	Layers:
	-	`sha256:e1869d0541db06822eb4b5de26d20095a2d7e642020a1dcbfe3a74afb178ec56`  
		Last Modified: Wed, 16 Dec 2026 06:18:05 GMT  
		Size: 4.4 MB (4357783 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ad916eb746fe2e37d07044b15c5335e8263ec629392e247796ffeb4acd09105`  
		Last Modified: Wed, 16 Dec 2026 06:18:05 GMT  
		Size: 14.7 KB (14667 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-21` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:3299b2169a04ccf0115886d5932f762fac1a99aa43b489f7353697686713f2fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **284.9 MB (284916998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44c7abdb3e76e03269c0c3c35baf65298f6692c7220093ad2d1a0643a6fd42c7`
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
# Wed, 16 Dec 2026 03:14:30 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:14:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:14:30 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 06:17:44 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:17:45 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:17:45 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:45 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:45 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:17:45 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:17:45 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:17:45 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:17:45 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:17:45 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:17:45 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:17:45 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:17:45 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fe2b1bc79932d5f86822a26f5918dd201e8c746d8c2099315ec0caec1a0ecc5`  
		Last Modified: Wed, 16 Dec 2026 03:15:24 GMT  
		Size: 218.7 MB (218693553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853a91a89d025e3405c4942dd521916277d5090c6be4118414a3844a61daa5d2`  
		Last Modified: Wed, 16 Dec 2026 06:18:28 GMT  
		Size: 27.9 MB (27903462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ade5900c0849cc30a9c34a639af4c4688b5b916bceffb182c0d79b19fb0adb7e`  
		Last Modified: Wed, 16 Dec 2026 06:18:28 GMT  
		Size: 9.4 MB (9351267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:baec04cfb6b1bc6800b2018aefca6cda8294423f4a97736c856df8305e16d474`  
		Last Modified: Wed, 16 Dec 2026 06:18:27 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b1e9fec984808c77d319ef959e2f3c30b5b2bd024a5d708fa3506f6b133321`  
		Last Modified: Wed, 16 Dec 2026 06:18:27 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-21` - unknown; unknown

```console
$ docker pull maven@sha256:5b62b6c0b6eab1a31d14eb13549cc24c14cf328def22085a7c18fefbd163b4e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4379105 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:513bd88ff94f3cebce6d20a042a2e3e30ff8cb36a9705aefb2bedeab4bbc4a93`

```dockerfile
```

-	Layers:
	-	`sha256:7d1748cc7802f40f66568c10699111f15cec4d91eb0874d8e4cfcee63021895e`  
		Last Modified: Wed, 16 Dec 2026 06:18:27 GMT  
		Size: 4.4 MB (4364305 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f79c09295e506339ba5e191b58e0c090c3b52a686407fc42b692b49d3bd83756`  
		Last Modified: Wed, 16 Dec 2026 06:18:27 GMT  
		Size: 14.8 KB (14800 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-21` - linux; ppc64le

```console
$ docker pull maven@sha256:6c30497f129a5d56736fc0b8756dfc49eb4f2c95d3dae3c12c54040ec081437a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.7 MB (296699296 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b413ed02e43b22304533f7d1b1e803ae6232d74fc826184c6d63e945b30519c`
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
# Wed, 16 Dec 2026 06:53:27 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:53:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 06:53:27 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 15:23:58 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 15:23:59 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 15:23:59 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 15:23:59 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 15:23:59 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 15:23:59 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 15:23:59 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 15:23:59 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 15:24:00 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 15:24:00 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 15:24:00 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 15:24:00 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 15:24:00 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad0a58234286cc4dca5929caa828c40067c9c65fef1a3c283453e98a24bce46c`  
		Last Modified: Wed, 16 Dec 2026 06:54:50 GMT  
		Size: 220.4 MB (220374295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c16c3b685e6cda223ced65ef3e9e88c1cf6d2512047a673061c91213b38cdbb`  
		Last Modified: Wed, 16 Dec 2026 15:25:17 GMT  
		Size: 32.6 MB (32561952 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9decbe76c0bc71bce58ea6541399e78ead6aa7e6e617880d71968bd79161434e`  
		Last Modified: Wed, 16 Dec 2026 15:25:16 GMT  
		Size: 9.4 MB (9351272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:997eca60acd57d19280390078b813c670401de03bcfe7269e8a319f31b1e7586`  
		Last Modified: Wed, 16 Dec 2026 15:25:16 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4a7adb11a8fd62249e74fe97a5f7dcaf5842b6797a5da52aaed1dd4956a44df`  
		Last Modified: Wed, 16 Dec 2026 15:25:16 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-21` - unknown; unknown

```console
$ docker pull maven@sha256:6cdb55bc31f35ef0b20011611763ec21bac909409165a42773d32002570c715e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4372513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0a6314ba713d817dac4b01780b1c3846e2b17997a6ef0c0def3c310c950c57d`

```dockerfile
```

-	Layers:
	-	`sha256:422448cee421c9b77c11b94ca4303ee3879f84794411cdaf297b667cf54d9f54`  
		Last Modified: Wed, 16 Dec 2026 15:25:16 GMT  
		Size: 4.4 MB (4357798 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:320d929a8fb8ed034c1ecbc4b1d3f77e440c4bbc6c70bad8ea0c52cab06d601d`  
		Last Modified: Wed, 16 Dec 2026 15:25:16 GMT  
		Size: 14.7 KB (14715 bytes)  
		MIME: application/vnd.in-toto+json
