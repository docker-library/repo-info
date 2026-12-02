## `maven:3-sapmachine-21`

```console
$ docker pull maven@sha256:bd61adc281f6d1553680ec4559ac6c484d7b4e56ed25e7a6379f38847df32b9f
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
$ docker pull maven@sha256:8ec8bc64c52ca24c143239c86339f9d3b18316b967271d5efedc7ae868e679ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **287.5 MB (287461864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:679813c7a0864eecb4cf5ea9ad68834cd18f68257ff58cd4537ce76a0f11e59b`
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
# Wed, 02 Dec 2026 05:23:46 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 05:23:46 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:39:32 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:39:33 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:39:33 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:33 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:33 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:39:33 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:39:33 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:39:33 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:39:33 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:39:33 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:39:33 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:39:33 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:39:33 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf9691bf8bfd0ab589d4405a9a8f6ad5071a96ca402fb60e9205bc87d678fe16`  
		Last Modified: Wed, 02 Dec 2026 05:24:09 GMT  
		Size: 222.9 MB (222888027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f950e5c66a1b92921b22f1aa8877fd7fd1f0d95dcf81edaef4b7589bbd96873`  
		Last Modified: Wed, 02 Dec 2026 08:39:47 GMT  
		Size: 25.4 MB (25427745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:743bb6dbb96fd8b4892b92d16236a7d0cdef537a265064c8442bd76ec5c7c376`  
		Last Modified: Wed, 02 Dec 2026 08:39:47 GMT  
		Size: 9.4 MB (9351268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4df4c1a2bfa0a7e010d2d5bdacfb3379c23c2d9f30427c160cfcb4c1c3a5a7`  
		Last Modified: Wed, 02 Dec 2026 08:39:46 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f616df6edc3d3a52b57b3e4f82f175c64e41d6b3aec50b7981d9d423bff5b8b5`  
		Last Modified: Wed, 02 Dec 2026 08:39:46 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-21` - unknown; unknown

```console
$ docker pull maven@sha256:3334847a494cb1288446ec1e80b854a67ba598f2a19a47dd55fbdb18c028d634
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4315801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3417c6514135b59d6a67b024571fe49236059dae4ea119bf66a5d866fb44f85`

```dockerfile
```

-	Layers:
	-	`sha256:b80792a1f504f8d296ccacf0a1dfbf80508577b1ea5153d1504c7876c240e8e6`  
		Last Modified: Wed, 02 Dec 2026 08:39:46 GMT  
		Size: 4.3 MB (4301134 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66b3c8aed2aac6ba8c261b4de719207335d365e183288d39853f007fd052263e`  
		Last Modified: Wed, 02 Dec 2026 08:39:46 GMT  
		Size: 14.7 KB (14667 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-21` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:89fafa3d84340f1a050f81724e79d2aa7c1ad93354f5bedc7dec8b936a7e4c04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **284.8 MB (284767020 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:303291b1296b9feddbf2e96a253521ecfd9816f8cc494f3921eced042a5e61e2`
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
# Wed, 02 Dec 2026 05:23:48 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 05:23:48 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:44:54 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:44:55 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:44:55 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:55 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:55 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:44:55 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:44:55 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:44:55 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:44:55 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:44:55 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:44:55 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:44:55 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:44:55 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdcbbe38d0d83d1953dd4a5a04a83c746b43d1de289fed7e2dd5a5fecf1b9793`  
		Last Modified: Wed, 02 Dec 2026 05:24:13 GMT  
		Size: 221.0 MB (220951745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e41ef80d93688428cf9fb058a9bda9ab29c6cbc108f1fdc15fd8c3b8a4b0c678`  
		Last Modified: Wed, 02 Dec 2026 08:45:08 GMT  
		Size: 25.5 MB (25498621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09acd9d9a14ffb81cbed5a5e07463214f51a1b076e772ad61f5ed9ea471f2eaf`  
		Last Modified: Wed, 02 Dec 2026 08:45:08 GMT  
		Size: 9.4 MB (9351275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:796a365ffeb0fb0bcb65de1d10e201ca6a64bda1faeec5508195301b8f2ddfea`  
		Last Modified: Wed, 02 Dec 2026 08:45:07 GMT  
		Size: 846.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ebd261ffef3bddce224e004828a557b717178df8a5ebd21df718e6ca9a0fc40`  
		Last Modified: Wed, 02 Dec 2026 08:45:07 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-21` - unknown; unknown

```console
$ docker pull maven@sha256:cf42f32fce5aa100b93dce5ca46b1cc56cd6d48fd99e5bc73ef092e33a2489ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4322456 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee3e11d41c50bc9d3ef854b9946d617c78cc9bbe1cef9e4f46033896633f9919`

```dockerfile
```

-	Layers:
	-	`sha256:4a97962a76ab56ff7e41ce3a551c01297f4b1e1e4cd6bb101a61a8c3f75c60ca`  
		Last Modified: Wed, 02 Dec 2026 08:45:07 GMT  
		Size: 4.3 MB (4307656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f87de50c1bcfdbab7045c0a324cc4e698c28c69223415c895a01d8c68ab511ea`  
		Last Modified: Wed, 02 Dec 2026 08:45:07 GMT  
		Size: 14.8 KB (14800 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-21` - linux; ppc64le

```console
$ docker pull maven@sha256:69c45628274493322ef81d67499cdb177e6e2bf7029fc6e825cc8f83231f71d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **294.1 MB (294087433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56705c3e57d5f52231b6bbe4fdfbdefecafd7938d355cec7b0778000e0b8fbd1`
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
# Fri, 20 Nov 2026 04:25:43 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:25:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Fri, 20 Nov 2026 04:25:43 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 02:19:01 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 02:19:02 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Tue, 01 Dec 2026 02:19:02 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Tue, 01 Dec 2026 02:19:02 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Tue, 01 Dec 2026 02:19:02 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Tue, 01 Dec 2026 02:19:02 GMT
ENV MAVEN_HOME=/usr/share/maven
# Tue, 01 Dec 2026 02:19:02 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Tue, 01 Dec 2026 02:19:04 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Tue, 01 Dec 2026 02:19:04 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Tue, 01 Dec 2026 02:19:04 GMT
ARG USER_HOME_DIR=/root
# Tue, 01 Dec 2026 02:19:04 GMT
ENV MAVEN_CONFIG=/root/.m2
# Tue, 01 Dec 2026 02:19:04 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Tue, 01 Dec 2026 02:19:04 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6c769a4f95bc536aae313c2bf7fcbf46e8cc18ed65fefad2a8ccfc1b5b7a63b4`  
		Last Modified: Tue, 10 Nov 2026 20:09:39 GMT  
		Size: 34.4 MB (34406239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec72392af98405efeb7105112920e7ad0b8e99ec9d49d071d033aa5d9cd126ff`  
		Last Modified: Fri, 20 Nov 2026 04:26:31 GMT  
		Size: 220.4 MB (220377184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:840ddc418a56bc6fa719da8d854f7b56d8addd68da56d96af2d2434272411837`  
		Last Modified: Tue, 01 Dec 2026 02:19:40 GMT  
		Size: 30.0 MB (29951727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a6e5b07a31d610acac0681b4cc8c58b3f9fa2eabd7efe843e048ec9facdd5d9`  
		Last Modified: Tue, 01 Dec 2026 02:19:40 GMT  
		Size: 9.4 MB (9351275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52cafc7eac27414d8fa482aceef63d13af05d4e505c57f33d4f4caf77b8dacab`  
		Last Modified: Tue, 01 Dec 2026 02:19:39 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:affe20592d7f86043f5c2bd24eb657513b4329eb7990907a1ff4df1ee46f7c30`  
		Last Modified: Tue, 01 Dec 2026 02:19:39 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-21` - unknown; unknown

```console
$ docker pull maven@sha256:77877e73a0c17a77d9b037d196bd60d7ac85e1f2cc7064a9ca4277c7a643716a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4316245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2f5a73dcb002297ef15df05a186fdff3a895f93821142e2569a0e7fee32b8f5`

```dockerfile
```

-	Layers:
	-	`sha256:ff3fc7f67ad812ef52f126f50c53b49dc5701edede7ac0d7095c12319fe3d02e`  
		Last Modified: Tue, 01 Dec 2026 02:19:39 GMT  
		Size: 4.3 MB (4301529 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:313b29325b7019f4847c58e53a1aa42667716abafa16a071617530eae235451b`  
		Last Modified: Tue, 01 Dec 2026 02:19:39 GMT  
		Size: 14.7 KB (14716 bytes)  
		MIME: application/vnd.in-toto+json
