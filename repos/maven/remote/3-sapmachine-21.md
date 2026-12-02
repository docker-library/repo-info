## `maven:3-sapmachine-21`

```console
$ docker pull maven@sha256:991e3d71eb3a1ddc2feaed56e601c8bc68b6e110b6dd1a0a891a6b0d30c9e130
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
$ docker pull maven@sha256:dc03a5e44bb60673114cb95ddbda24ef15f1530403b7fa2a4fe695ac5213a26f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.8 MB (296801089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bac0282b75897488df2aac1a2e89bf5061769a6547175f4cf924a2427e40b653`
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
# Wed, 02 Dec 2026 06:34:32 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:34:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 06:34:32 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 12:24:32 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 12:24:33 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 12:24:33 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:24:33 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:24:33 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 12:24:33 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 12:24:33 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 12:24:34 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 12:24:34 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 12:24:34 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 12:24:34 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 12:24:34 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 12:24:34 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2689c5fe79526cfe24d9054cf3e7d8417c31b383d29403a31c6e92a97501912`  
		Last Modified: Wed, 02 Dec 2026 06:35:20 GMT  
		Size: 223.1 MB (223065181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7deac1bff543eb29e61521437923d4f22d1879e4f392782795dfbca4fa93da2e`  
		Last Modified: Wed, 02 Dec 2026 12:25:14 GMT  
		Size: 30.0 MB (29973852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f244212ef672d19186dca18a7cfa70928bfc91108c0c7f23f8ccbdef7091234a`  
		Last Modified: Wed, 02 Dec 2026 12:25:14 GMT  
		Size: 9.4 MB (9351269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:088706d3e20592bfe47396e081222af5f1d10fa33871a4e1844a2c447ad3397f`  
		Last Modified: Wed, 02 Dec 2026 12:25:13 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28e1f39c538feec7daa49a5830915fc7be9d20a52b4a8bc3f0ac89f4144a73aa`  
		Last Modified: Wed, 02 Dec 2026 12:25:13 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-21` - unknown; unknown

```console
$ docker pull maven@sha256:4f7bdb493b4214c481917ac39cdada48f75339b2ddcf122a53c756350e3c28e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4316280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e660ea162d5ccd0472ef9dca666186b7a1f25ef4dcdc9f9ffda8e55184668f5`

```dockerfile
```

-	Layers:
	-	`sha256:68530348f28d15430a4da7b1117ece5b14eb035843b5f38362d021623f37152c`  
		Last Modified: Wed, 02 Dec 2026 12:25:13 GMT  
		Size: 4.3 MB (4301563 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0aab49021aa521a63a896a296c523ee2bd6d21e0fd83e3dd2574d891aa97e7a3`  
		Last Modified: Wed, 02 Dec 2026 12:25:13 GMT  
		Size: 14.7 KB (14717 bytes)  
		MIME: application/vnd.in-toto+json
