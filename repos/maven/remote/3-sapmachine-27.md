## `maven:3-sapmachine-27`

```console
$ docker pull maven@sha256:ca7451abc4597e8a7f213a1cc42b53153e905d1a9e576d1962ec127f8409e568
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
$ docker pull maven@sha256:c15aa08ef0e1c4ba54274a23c626f33b5b9d2634cc46f0d816309e295f8f771c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.3 MB (204252032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e377da61fd6fb2a0bb481e725295c29bf53b15b7eca69608a3e41bb685e3d893`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Tue, 10 Nov 2026 18:35:15 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:35:15 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:35:15 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:35:17 GMT
ADD file:54dafd97985c3ec227e2c96be9290657cf2ab456885b5fc8a24c9278bca65e60 in / 
# Tue, 10 Nov 2026 18:35:18 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:31:20 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:31:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Fri, 20 Nov 2026 03:31:20 GMT
CMD ["jshell"]
# Mon, 30 Nov 2026 22:39:30 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:39:30 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:39:30 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:39:30 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:39:30 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:39:30 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:39:30 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:39:30 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:39:30 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:39:30 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:39:30 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:39:30 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:39:30 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:8e8df94085bf9af8de500d2042195f1819a4c381b7f3be2a6b920cab65039050`  
		Last Modified: Tue, 10 Nov 2026 20:09:19 GMT  
		Size: 29.8 MB (29793297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb85953ae4c59649e76e5acb01cbceb53bab74a2c8d49c96ea3dd8868948cd2b`  
		Last Modified: Fri, 20 Nov 2026 03:31:38 GMT  
		Size: 139.7 MB (139679512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5a04984a176a75b0e8bb77fd6ce9b452a3cff18083e89cb55ab502ae4d7db93`  
		Last Modified: Mon, 30 Nov 2026 22:39:43 GMT  
		Size: 25.4 MB (25426936 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af1f9725d79ed3885e66b9aaab7009b567832b2bbdd744bafff93af14b622d78`  
		Last Modified: Mon, 30 Nov 2026 22:39:43 GMT  
		Size: 9.4 MB (9351279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d762ed74e6e54a6e86bd484987bea4fc506822dca399b7ca3f8576b620c997a`  
		Last Modified: Mon, 30 Nov 2026 22:39:42 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94beff5ded7298afff1ffae2b299d02001574937890f77215fa969699041cb7d`  
		Last Modified: Mon, 30 Nov 2026 22:39:42 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:07a36109a8560c5a2ac0e904e5d15dbd306c03c1ceb1cd1b10e96dc6df200a77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4259331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29199e25dc81b4cdb3b530522abd0e2171348a06de0f4da293e2335b15973b62`

```dockerfile
```

-	Layers:
	-	`sha256:aae846ab3d594a5700f9693ad7ea63eb1a8ce4a51a038d4b97168b261dd7f753`  
		Last Modified: Mon, 30 Nov 2026 22:39:43 GMT  
		Size: 4.2 MB (4243420 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c756ce042b9e1a04eedf9db4906d3293393da504cccddc9bdbdbd557787991aa`  
		Last Modified: Mon, 30 Nov 2026 22:39:42 GMT  
		Size: 15.9 KB (15911 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-27` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:e32805f0cd2f53a8d2701fc936a0988b6625cf6f280af1e0ea5b6c1e5fd6a8a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.6 MB (202584321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4715e5f94f19ac1ebe5ea157eff4cbe59b687095317cbd429c5a5f803b7108a`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Tue, 10 Nov 2026 18:31:19 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:31:19 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:31:19 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:31:22 GMT
ADD file:2a6d7d3511af5b48de2ccdad66ef2aa7544bf264ce928935ad4469c76a66169b in / 
# Tue, 10 Nov 2026 18:31:22 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:33:16 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:33:16 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Fri, 20 Nov 2026 03:33:16 GMT
CMD ["jshell"]
# Mon, 30 Nov 2026 21:40:58 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 21:40:58 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:40:58 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:58 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:58 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:40:58 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:40:58 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:40:58 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:40:58 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:40:58 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:40:58 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:40:58 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:40:58 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6542099f24f28e8effaa18375a01b636d7898b6807da55b7c2d7a7a8d9eb103c`  
		Last Modified: Tue, 10 Nov 2026 20:09:25 GMT  
		Size: 29.0 MB (28965318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80cf2b0e5b01484de16bd75fd700b25748556e7ed00ede256c74eaf616c70a6`  
		Last Modified: Fri, 20 Nov 2026 03:33:34 GMT  
		Size: 138.8 MB (138772428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62650ab7a7021690dbff08c8d365ea8e259c52943918d317fd7386f3bbf6be45`  
		Last Modified: Mon, 30 Nov 2026 21:41:12 GMT  
		Size: 25.5 MB (25494283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a4859f4adfd8d9d874994c18346b0f541c04493c86bf455f7fbd7e8f959662e`  
		Last Modified: Mon, 30 Nov 2026 21:41:11 GMT  
		Size: 9.4 MB (9351287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0e61114606dde0b52d110d67aec48d8d20c160f45a2a4342239bc4b554036d`  
		Last Modified: Mon, 30 Nov 2026 21:41:11 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d773fe248f440bd14d41fcf9598f700bd5a0dfe1feb4a6f6b223b43836cafe7e`  
		Last Modified: Mon, 30 Nov 2026 21:41:11 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:d8333eae4f19be076b3f3a47ce15f23629d117f8fe1abad56b2c8c8a6048250c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4266079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93ab1fd62aad870916b25c598faa41be3c01b9606ec65b70c00ac7819839f31f`

```dockerfile
```

-	Layers:
	-	`sha256:8d56cd17ecc47d705098d4f1a48f166a3bbb74b6649340ffc15d008e1323e444`  
		Last Modified: Mon, 30 Nov 2026 21:41:11 GMT  
		Size: 4.2 MB (4249987 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2dacd0f251490d3403300c3260951cf8be8766beb58182181015b6485af2ba3a`  
		Last Modified: Mon, 30 Nov 2026 21:41:11 GMT  
		Size: 16.1 KB (16092 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-27` - linux; ppc64le

```console
$ docker pull maven@sha256:b5118cc96bdcb9a1eab322f726f9defe64c09470535c24e7c9cccc6b24e20b92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.7 MB (212690946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1cc1064dfe2a793dddda39b5485f50691b210995dc89c75b07b6cbd6ad8039e4`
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
# Fri, 20 Nov 2026 09:30:06 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 23 Nov 2026 20:32:29 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 23 Nov 2026 20:32:29 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 23 Nov 2026 20:32:29 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 23 Nov 2026 20:32:29 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 23 Nov 2026 20:32:29 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 23 Nov 2026 20:32:29 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 23 Nov 2026 20:32:30 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 23 Nov 2026 20:32:30 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 23 Nov 2026 20:32:30 GMT
ARG USER_HOME_DIR=/root
# Mon, 23 Nov 2026 20:32:30 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 23 Nov 2026 20:32:30 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 23 Nov 2026 20:32:30 GMT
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
	-	`sha256:6ce732e2c83ed3d0578a04b3505e04c20514cec6545e86cbf40d60b4e45474cb`  
		Last Modified: Fri, 20 Nov 2026 09:30:48 GMT  
		Size: 30.0 MB (29980043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cd329e73606ab7eacd5080c6af6cc3312a13353253a3c4e8082b6e06405a4db`  
		Last Modified: Mon, 23 Nov 2026 20:32:56 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9230bddb7e0539a68dab80a890a16611d20e61cc433c1715cf330ed4cd66ebfb`  
		Last Modified: Mon, 23 Nov 2026 20:32:56 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee37f195713127a696f4460fab361515bae14da735677dd7eafb26f87962750e`  
		Last Modified: Mon, 23 Nov 2026 20:32:56 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:d897d1155535135eb8dde7200a25c254eb70bcd847bec594cd97e9ea812a2992
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4266331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bea269f060b16d7cd10cc6183e5871b05a6fad3ef002c5f4ee46ff684dc01439`

```dockerfile
```

-	Layers:
	-	`sha256:30bb05c2ae1781a504098296eb7d8d61b1ae926a7bf9c2a9d32defebe0b1f57e`  
		Last Modified: Mon, 23 Nov 2026 20:32:56 GMT  
		Size: 4.3 MB (4250346 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:324af774ff8a4ec06987722ed8b2a8db8cc3f4f3bdb4ac303617d5631c1688b0`  
		Last Modified: Mon, 23 Nov 2026 20:32:56 GMT  
		Size: 16.0 KB (15985 bytes)  
		MIME: application/vnd.in-toto+json
