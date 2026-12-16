## `maven:3-sapmachine-27`

```console
$ docker pull maven@sha256:89ed3b810fb61e75b2b9f2dbc64b2dbf25ade479585c957497a9f89d2e729384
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
$ docker pull maven@sha256:7dc429a978159b2c08444f539db5c5cea9e3389676eaa1829a819e04185b6b58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **206.7 MB (206712359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:764f5e2c01c9a1e0d349ab8ea9993a3dc4e053916c40b61741536f0b05c536e1`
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
# Wed, 16 Dec 2026 06:17:52 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:17:52 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:17:52 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:52 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:52 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:17:52 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:17:52 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:17:53 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:17:53 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:17:53 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:17:53 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:17:53 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:17:53 GMT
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
	-	`sha256:5a48cc7e4ba90679ff78d19187f3c44cfa12893334ea3ce1ab2cddb778c4526d`  
		Last Modified: Wed, 16 Dec 2026 06:18:34 GMT  
		Size: 27.9 MB (27866342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e52c8694af7cca09dce97e300a4c97750869434093d560b2337a292adfb6c7a5`  
		Last Modified: Wed, 16 Dec 2026 06:18:34 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3c3bf7bc894b1418797edff84ea819c537dedb1d4ced28a4d19e615f09318fc`  
		Last Modified: Wed, 16 Dec 2026 06:18:33 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a73db5a3511b93bc5ca17cea7e61a4316a3f036febd7f5c19bda5c6389626b4a`  
		Last Modified: Wed, 16 Dec 2026 06:18:34 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:8ac3ecffdc6d71019195fccc7f7c31ac2986c9dbb9352c8798869b4764e82d59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4316014 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c60a37b251a549292122b6b1ca92a5a5d4989ab359d7c7f60a3f11ee22b6bbd`

```dockerfile
```

-	Layers:
	-	`sha256:a48df10d5ec62dbb1a5bef56184cb78ba63374ec92206707ed919f5b3e15f1fd`  
		Last Modified: Wed, 16 Dec 2026 06:18:34 GMT  
		Size: 4.3 MB (4300103 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:194200297368310ab0fe1a7b9c4a956eddbb9322247647e22f571fecc207968e`  
		Last Modified: Wed, 16 Dec 2026 06:18:34 GMT  
		Size: 15.9 KB (15911 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-27` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:c005a863e166d0883292f0c567d971c22478ac1a585987a4b99835a71d87b505
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.0 MB (205011612 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:20cce707200fe190bae203247a51264f2760dc8eacb619020697a6c7b607b553`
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
# Wed, 16 Dec 2026 06:18:09 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:18:10 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:18:10 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:18:10 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:18:10 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:18:10 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:18:10 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:18:10 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:18:10 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:18:10 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:18:10 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:18:10 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:18:10 GMT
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
	-	`sha256:938b39c0a42cb1d18074bebb31b3fa469377442a9900ecb29d0d166804c06114`  
		Last Modified: Wed, 16 Dec 2026 06:18:49 GMT  
		Size: 27.9 MB (27903501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e42517ede3f5288b4266cb7a7af6fc89b157a52596d226c94c876c8ea550dc47`  
		Last Modified: Wed, 16 Dec 2026 06:18:49 GMT  
		Size: 9.4 MB (9351267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32821dc6aac72e50fef80ba03b23072d1cf4ac5fcaa691f424f17827172b46fb`  
		Last Modified: Wed, 16 Dec 2026 06:18:48 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7449876bd37b8b755540aaf9ff5682f935d7bca0e2222ca282b03025e8551190`  
		Last Modified: Wed, 16 Dec 2026 06:18:48 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:98f751fc2aa21c28bf78b7880f04956c4ac69cdbc08f9a18d21f0bd950297dd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4322762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bed50cde6be845d9099dafe1e2df25d433d511cc8d1b9beeca6ce87af046c67`

```dockerfile
```

-	Layers:
	-	`sha256:786af3a27976957b04d839d66b34f4751d10694786a7051208c123e5bda75b7a`  
		Last Modified: Wed, 16 Dec 2026 06:18:48 GMT  
		Size: 4.3 MB (4306670 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:368c231e096d5bbb897004c400eaf2baee9d2b7757b5d7cc4e74161760de4778`  
		Last Modified: Wed, 16 Dec 2026 06:18:48 GMT  
		Size: 16.1 KB (16092 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-sapmachine-27` - linux; ppc64le

```console
$ docker pull maven@sha256:679ceff0a5b6e5947c4244536b90e8602510f9025320aa89351c24995f0e7d85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.3 MB (215275685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b11eab08cd05ee41cf7f4e2dde1f3899965626651f50d38091defadf963728a`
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
# Wed, 16 Dec 2026 15:28:30 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 15:28:30 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 15:28:30 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 15:28:30 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 15:28:30 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 15:28:30 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 15:28:31 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 15:28:32 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 15:28:32 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 15:28:32 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 15:28:32 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 15:28:32 GMT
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
	-	`sha256:be6e559341da187fcf42aaaee43e7de055c17881713abaaff6d509fba4131d77`  
		Last Modified: Wed, 16 Dec 2026 15:30:00 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7478912d53b5c4b06e97002278df517038bc8892ad0d70e177b64cae8b593998`  
		Last Modified: Wed, 16 Dec 2026 15:30:00 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4e4dcb5f76aa10ee45d440f573860c0051056b33de9d5a7e9cc502aae827e72`  
		Last Modified: Wed, 16 Dec 2026 15:29:59 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:dcc8779637a51683a1c2bbbc769fd0cf0c75c6564acbaf85bc4fd6e132142d19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4317443 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19cf037ec7600f1eb524521da67d04d08388ab74ba443d8dd5d41ec630c0af2f`

```dockerfile
```

-	Layers:
	-	`sha256:31b506a86f44e0219e7e0ebdc566132878f5bcadde529948275edc0b1f347dd4`  
		Last Modified: Wed, 16 Dec 2026 15:30:00 GMT  
		Size: 4.3 MB (4301458 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4cb5b4e712f1a9720a3167fce69336e9afab85936e64c2e14a431c2a53d1c070`  
		Last Modified: Wed, 16 Dec 2026 15:29:59 GMT  
		Size: 16.0 KB (15985 bytes)  
		MIME: application/vnd.in-toto+json
