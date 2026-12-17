## `maven:3-sapmachine-21`

```console
$ docker pull maven@sha256:d62dbe36e37e6c239c574115b8c7d3a721a7bc53d8ad97e11b39798abeb36e11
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
$ docker pull maven@sha256:9d08a2dea2c3b53630846ac4fbd8b44a5b86b483a7c0635b2c1826ca554ddfe1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **287.5 MB (287548237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83836ccb07a176727a824631b40599d4e99dd4f21e39b4cbdb260b45de7f3e4d`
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
# Thu, 17 Dec 2026 02:14:35 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:14:35 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:14:35 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:35 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:35 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:14:35 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:14:35 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:14:35 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:14:35 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:14:35 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:14:35 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:14:35 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:14:35 GMT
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
	-	`sha256:0304d4d64cb76769e00ec1a0e570c149db62a66e7d2059ea0892b8464b110646`  
		Last Modified: Thu, 17 Dec 2026 02:15:16 GMT  
		Size: 27.9 MB (27866501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2367773d85fde7a973e64aec0b1543502038de9f8c346afba9339df338725e65`  
		Last Modified: Thu, 17 Dec 2026 02:15:16 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0920a420370fce97bcc1f8ea9b6002091dcb8906dfef1a6743dde2d0b8d083e`  
		Last Modified: Thu, 17 Dec 2026 02:15:15 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a440f252a6659deeb6eb2362311f7b2a1745360efd43725e7ce65e9aaf22443`  
		Last Modified: Thu, 17 Dec 2026 02:15:15 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-21` - unknown; unknown

```console
$ docker pull maven@sha256:ad83c193fa23f69a52e3f045b5a4aa202e0e9d03b08fb1ca94832971734415a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4372462 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0faeb4ed057d5836031edf0a97087787d9be0cdb52ad43152cc17b3c40865c0c`

```dockerfile
```

-	Layers:
	-	`sha256:b6d91a837ae8758b6c7927547204cb2974601fb193f96b649202430ede169625`  
		Last Modified: Thu, 17 Dec 2026 02:15:15 GMT  
		Size: 4.4 MB (4357795 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4b754658c4884615ae3945eb397d637f918487ba44460b85c7d811424ce5e19`  
		Last Modified: Thu, 17 Dec 2026 02:15:15 GMT  
		Size: 14.7 KB (14667 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-21` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:312ee1d27a12499c4bdc6489790b4784fafe3187268484c1f6f733569330cbcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **285.0 MB (284967168 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8a13dbec6b762551bee8b09331dadcb3f7641d343babe460e27729139f0d8dd`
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
# Thu, 17 Dec 2026 02:14:35 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:14:35 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:14:35 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:35 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:35 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:14:35 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:14:35 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:14:35 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:14:35 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:14:35 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:14:35 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:14:35 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:14:35 GMT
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
	-	`sha256:e6c6842939dda5a9d557ec0d9055a3613c5bf782a900c56e8adc0e1825c72033`  
		Last Modified: Thu, 17 Dec 2026 02:15:21 GMT  
		Size: 27.9 MB (27903386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:121e58c0218bce91b8a0a6efc820021fc2073a397ac0c621e7e71cafd75b5676`  
		Last Modified: Thu, 17 Dec 2026 02:15:21 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a8c60d2300200a03b914f1f6df155c179c6dfb8c0ac5a580e7faac1b4b7801`  
		Last Modified: Thu, 17 Dec 2026 02:15:20 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:762b4de0eaeae328be3e69e36c4eb47b8d74fb93aaf540bd6d5955d3d4b80d0c`  
		Last Modified: Thu, 17 Dec 2026 02:15:20 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-21` - unknown; unknown

```console
$ docker pull maven@sha256:bef2818914691026ba3ca7549e8810051d7c7d16f7df2507622d117a50c07271
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4379117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9a47f5bbfd40ae19102c66e5ca63c51632254c827485d7475e7fd4cafda3aa7`

```dockerfile
```

-	Layers:
	-	`sha256:2a2091b2015672a3e614e35ed559555cd68bde6d082bf148e602ca4a3e3bb705`  
		Last Modified: Thu, 17 Dec 2026 02:15:21 GMT  
		Size: 4.4 MB (4364317 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df1eb3073623b2ed3c24f43d2a72879157168e6bfb5949e58d6261a954a4e842`  
		Last Modified: Thu, 17 Dec 2026 02:15:20 GMT  
		Size: 14.8 KB (14800 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-21` - linux; ppc64le

```console
$ docker pull maven@sha256:db99f45f3c61b620c7c0b2f08030e6fecfa0e6ebf6d285debcd47b4cb7d7b91e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.7 MB (296749528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f5c458572ba60016133e7cdea0dd8759d64d22ecfda53c62a24beca87d8a6f5`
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
# Thu, 17 Dec 2026 02:23:08 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:23:08 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:23:08 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:23:08 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:23:08 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:23:08 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:23:09 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:23:11 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:23:11 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:23:11 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:23:11 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:23:11 GMT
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
	-	`sha256:a0495866dbfe0006a45df29c5fba089e131f70a67ca0f48bb2157487ae6c5051`  
		Last Modified: Thu, 17 Dec 2026 02:25:06 GMT  
		Size: 9.4 MB (9401480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6750300848761847402ee06654e89e3a50bee2fb615f8fbc4a2ccfb998d5a99c`  
		Last Modified: Thu, 17 Dec 2026 02:25:06 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:123946d46d76580d01af652ba6938e44b6b7a9b642824d351eef6891b1eccf7b`  
		Last Modified: Thu, 17 Dec 2026 02:25:05 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-21` - unknown; unknown

```console
$ docker pull maven@sha256:d0c74c80676f6a8f28fba6a62c09054b9d5da23521507eb2026b73c69aa5ebe4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4372526 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3fccdab7e9e7663d3b342ef3acd404d210606e8b5f795a0ea50e23341f0e36d`

```dockerfile
```

-	Layers:
	-	`sha256:7472e3dc2adac78441b2dcbfc5ca76e97c4db9770c84309e5932796c0a7f35a3`  
		Last Modified: Thu, 17 Dec 2026 02:25:06 GMT  
		Size: 4.4 MB (4357810 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d09e506b92ded27ae3fc6fdc6ff6460e3847fe21a532247d993bb69d39b5d9a5`  
		Last Modified: Thu, 17 Dec 2026 02:25:05 GMT  
		Size: 14.7 KB (14716 bytes)  
		MIME: application/vnd.in-toto+json
