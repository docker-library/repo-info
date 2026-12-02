## `maven:3-sapmachine-25`

```console
$ docker pull maven@sha256:4c3b2ac37185f5178a7555b88706b44d92ef329a4ff68537c681444ca089a74a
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
$ docker pull maven@sha256:84442d4e082727e83bc1a7aa2c913dc63f9e9e0244773b436e67f4dd2eba65f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.8 MB (205815569 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d45c4b2151afab8edd82262fc125331a08c2a42fdda316d94479742f7e11ca6`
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
# Wed, 02 Dec 2026 05:23:15 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:15 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:39:38 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:39:38 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:39:38 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:38 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:38 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:39:38 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:39:38 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:39:38 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:39:38 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:39:38 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:39:38 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:39:38 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:39:38 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1b039f94a1d62d711501ac79f0543c0dbb47f9e94f53f9e87a9dc9255406eea`  
		Last Modified: Wed, 02 Dec 2026 05:23:35 GMT  
		Size: 141.2 MB (141241729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7e652c1f3a0e78c5ea2e614b6fd5773d5003c739b78ccba1a9e443eed47013d`  
		Last Modified: Wed, 02 Dec 2026 08:39:52 GMT  
		Size: 25.4 MB (25427740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15a2dab3f84c446bedd1d7d134df1941768ec9002670998a82eaf44a18c15e96`  
		Last Modified: Wed, 02 Dec 2026 08:39:51 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53b585e78fde2f1d81ac25aa997d5ba6c400693d3ec0dfc0579c443703a3baaa`  
		Last Modified: Wed, 02 Dec 2026 08:39:51 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7c8d4802aa238d1986ecf2dd1c65d49e749c7b137ce42b78b79b9a0bf2219ec`  
		Last Modified: Wed, 02 Dec 2026 08:39:49 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-25` - unknown; unknown

```console
$ docker pull maven@sha256:44346b2c0c6ef6a6d030342881743956e29f9b2981b33ea3735416a48359b72d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4260048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5a79b473599ef8bf0696f115986a421d015b81a96eaef617f37027b2f2bcf78`

```dockerfile
```

-	Layers:
	-	`sha256:963355013433a238e738546f1cb01f53dd1427d23f0053e9c48877634c7e66b5`  
		Last Modified: Wed, 02 Dec 2026 08:39:51 GMT  
		Size: 4.2 MB (4245381 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6318039fc623d33fdfe51c50341dfb311a0b3b27975e94102f385827aaf7e01b`  
		Last Modified: Wed, 02 Dec 2026 08:39:51 GMT  
		Size: 14.7 KB (14667 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-25` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:b8685177b77d74f19b46ff93ee348f42b153ee50defaedfcc71511e068aaea1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **203.9 MB (203905648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7be466982a8ad313825a792aeae6cde45e8436214bf9f7bd9edc9d32b5d9c525`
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
# Wed, 02 Dec 2026 05:23:08 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:08 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:44:58 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:44:58 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:44:58 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:58 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:58 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:44:58 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:44:58 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:44:58 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:44:58 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:44:58 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:44:58 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:44:58 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:44:58 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49cd4c34f6b55936b4c716eff88f8d72a5b8bfa48c53b0597689fda8fc086520`  
		Last Modified: Wed, 02 Dec 2026 05:23:27 GMT  
		Size: 140.1 MB (140090166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:241212b41fd0aba39a1af889fa2246b2c5f980acb8a5d5cfef76d32a14ac7abe`  
		Last Modified: Wed, 02 Dec 2026 08:45:11 GMT  
		Size: 25.5 MB (25498820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be5a50a4e36972a33ad074a3a491775368593da497c2d183037ecc6680b75cac`  
		Last Modified: Wed, 02 Dec 2026 08:45:10 GMT  
		Size: 9.4 MB (9351282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95b12d26d96b858a75b291d33181f39ee3af7cf1dbbb217b467fac13a8fd19aa`  
		Last Modified: Wed, 02 Dec 2026 08:45:10 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a18700327ad3873472866e9fbfb1481184a31b8d592fbdf3c005034d5782e40f`  
		Last Modified: Wed, 02 Dec 2026 08:45:10 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-25` - unknown; unknown

```console
$ docker pull maven@sha256:5254438f3cfaca9c909cc6f8d11a255acfafa23287cecd2f2424ca6d5a1ad77e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4266700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a22e39916717a76414762a6c3a760223282e6ca2fe0acba6b884176aa7e5fd60`

```dockerfile
```

-	Layers:
	-	`sha256:d42fa455313bdc47b875fbbfd8de483cefa8e6b8d04a91e900d72f3a6a7c2918`  
		Last Modified: Wed, 02 Dec 2026 08:45:10 GMT  
		Size: 4.3 MB (4251900 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a1e632262dd9886bfebea8ee227a49c1af5077e69e3af431df5c41d21b44b6c4`  
		Last Modified: Wed, 02 Dec 2026 08:45:10 GMT  
		Size: 14.8 KB (14800 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-25` - linux; ppc64le

```console
$ docker pull maven@sha256:81776735ceac281fa6c49fbb13472961537c7380524d589fe16da339dd7fa8bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.4 MB (210399773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b8fcd5da25a00dbfaa6321fd75173d0aec95452f5814e7a66aaa1e81e668681`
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
# Fri, 20 Nov 2026 04:22:26 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:22:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Fri, 20 Nov 2026 04:22:26 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 02:20:21 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 02:20:21 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Tue, 01 Dec 2026 02:20:21 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Tue, 01 Dec 2026 02:20:21 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Tue, 01 Dec 2026 02:20:21 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Tue, 01 Dec 2026 02:20:21 GMT
ENV MAVEN_HOME=/usr/share/maven
# Tue, 01 Dec 2026 02:20:21 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Tue, 01 Dec 2026 02:20:22 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Tue, 01 Dec 2026 02:20:22 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Tue, 01 Dec 2026 02:20:22 GMT
ARG USER_HOME_DIR=/root
# Tue, 01 Dec 2026 02:20:22 GMT
ENV MAVEN_CONFIG=/root/.m2
# Tue, 01 Dec 2026 02:20:22 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Tue, 01 Dec 2026 02:20:22 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6c769a4f95bc536aae313c2bf7fcbf46e8cc18ed65fefad2a8ccfc1b5b7a63b4`  
		Last Modified: Tue, 10 Nov 2026 20:09:39 GMT  
		Size: 34.4 MB (34406239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1de2deb3560b3d401c22621cf13639140edd6cfbfa7d434c418f577a27665df0`  
		Last Modified: Fri, 20 Nov 2026 04:23:06 GMT  
		Size: 136.7 MB (136689466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e16d77f64d7129a047bb9ebf5ef26d1071e97d4f5088b07df92450038b55c23c`  
		Last Modified: Tue, 01 Dec 2026 02:21:01 GMT  
		Size: 30.0 MB (29951783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c26cb096e3e7ec19d239e77c8fef2b5cdeced395d1482860a890f35ffd3c07ee`  
		Last Modified: Tue, 01 Dec 2026 02:21:00 GMT  
		Size: 9.4 MB (9351275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecd3382bae76d2c904253a88a388c42c2b6b54bc78a24158f593ffa4e1005ed7`  
		Last Modified: Tue, 01 Dec 2026 02:20:59 GMT  
		Size: 853.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19be3005a44901285712cff84afdda9ce0d76a19f462b641eab7668c58f989cf`  
		Last Modified: Tue, 01 Dec 2026 02:21:00 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-25` - unknown; unknown

```console
$ docker pull maven@sha256:a5e9155af6dcffc549be645443c2630a901dda432d9e506671a8845cb1e5287c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4261809 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8c9c78a61a38be6d971304fc55be8ec4f4d65280e2c5004f0b9a3d5adf52f70`

```dockerfile
```

-	Layers:
	-	`sha256:12ca0f790aba9d6406a6d1d13b8c2d68e2a567b5bd2fb1e6062423b406e1a073`  
		Last Modified: Tue, 01 Dec 2026 02:21:00 GMT  
		Size: 4.2 MB (4247092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3748a91a9a90d9b9496c6734eafe6856d952cabcf99c7de98c0fbbe96d25295e`  
		Last Modified: Tue, 01 Dec 2026 02:20:59 GMT  
		Size: 14.7 KB (14717 bytes)  
		MIME: application/vnd.in-toto+json
