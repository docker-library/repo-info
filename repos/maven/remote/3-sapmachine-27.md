## `maven:3-sapmachine-27`

```console
$ docker pull maven@sha256:c361999131fae8044bf68dcf3717973237ad7e7c40ea455f7195f44c856b09be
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
$ docker pull maven@sha256:940a2d7a69cd427c3368da4c62ef3569224c625a591a7fb1088c318bf3a98614
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.4 MB (215379626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce561d4f53a170e04845540861ec4647cec3a9f5c18d2063b864949de486fff9`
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
# Wed, 02 Dec 2026 06:27:46 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:27:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 06:27:46 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 12:27:17 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 12:27:18 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 12:27:18 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:27:18 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:27:18 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 12:27:18 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 12:27:18 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 12:27:19 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 12:27:19 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 12:27:19 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 12:27:19 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 12:27:19 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 12:27:19 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7423bb2d4bde2a21dc619139c59223bf89c42d97e1773008cc4bc93712405d03`  
		Last Modified: Wed, 02 Dec 2026 06:28:28 GMT  
		Size: 141.6 MB (141643758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e64c97deba9c5c28c0fa8d72fa2c90019e7b7c25a6e4c45f6352780ef1ad6d57`  
		Last Modified: Wed, 02 Dec 2026 12:27:59 GMT  
		Size: 30.0 MB (29973807 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fed7256ecde2ab70b90809b6e3edb1dd6663044efb717c52126e4683b87cf41`  
		Last Modified: Wed, 02 Dec 2026 12:27:59 GMT  
		Size: 9.4 MB (9351272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f75feec893f25135ab42f0790bae13dfc262c1a18004c57809bd9c536efc0f0`  
		Last Modified: Wed, 02 Dec 2026 12:27:58 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d0a28f93217d86dc74ed4e451130d20dd57356272091c5848a2718d6148940`  
		Last Modified: Wed, 02 Dec 2026 12:27:58 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-27` - unknown; unknown

```console
$ docker pull maven@sha256:771a57d1201a78b86d578910eec2f831237a057745eed17e636a0ec01d30707f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4261208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:965d0c18ac2babeb2c7c02421e379ff5896cfd5280fb39206f8bf769f4f2f2d5`

```dockerfile
```

-	Layers:
	-	`sha256:6ffb07562abc648732291f89d7f384565fc5cdb85139fa4039f7ad03d87eed27`  
		Last Modified: Wed, 02 Dec 2026 12:27:58 GMT  
		Size: 4.2 MB (4245223 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05644c593798d0c6976a2a2cdabad71ec74c39630ca9a4fa8c6c434e5d07667c`  
		Last Modified: Wed, 02 Dec 2026 12:27:58 GMT  
		Size: 16.0 KB (15985 bytes)  
		MIME: application/vnd.in-toto+json
