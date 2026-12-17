## `maven:3-sapmachine-17`

```console
$ docker pull maven@sha256:f5df306fe0163c2b9748a9037a231dc3868cdbe772caff5b2cfbcabf5255db64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-sapmachine-17` - linux; amd64

```console
$ docker pull maven@sha256:7c8914ccd5cd7184a0b5e73c38acc86764e3e322ae44169e72d7bba5a43366bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.3 MB (272322120 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d24466343304ff4a23d7f5d29cd5e19ef7849c6ac017b2bb6feab5ce84e42634`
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
# Wed, 16 Dec 2026 03:02:21 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-17-jdk=17.0.21.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:02:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17
# Wed, 16 Dec 2026 03:02:21 GMT
CMD ["jshell"]
# Thu, 17 Dec 2026 02:14:36 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 02:14:36 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:14:36 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:36 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:36 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:14:36 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:14:36 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:14:36 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:14:36 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:14:36 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:14:36 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:14:36 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:14:36 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44582e75451d789d1b246bd466fde4ba2f801191aa5124b119ea15e815d6317b`  
		Last Modified: Wed, 16 Dec 2026 03:03:09 GMT  
		Size: 205.3 MB (205257351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47b6df8e46560349df91a6ccac664aa5eeef71ebbf28a5e30af50de150b75a2e`  
		Last Modified: Thu, 17 Dec 2026 02:15:45 GMT  
		Size: 27.9 MB (27866418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a440f4be160aa8ac3aba75064b2e82f80c6dae4a38b580c8bec7a8651688229`  
		Last Modified: Thu, 17 Dec 2026 02:15:45 GMT  
		Size: 9.4 MB (9401498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed476c16853d6afbf71e497b014fa2c37ff4b137cab085deeb24da27cfdbd50`  
		Last Modified: Thu, 17 Dec 2026 02:15:45 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7f393a6a57fd7f7b012ed33d200a83ca6dd7b0947d5bf42cfee88085b3fd41e`  
		Last Modified: Thu, 17 Dec 2026 02:15:45 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-sapmachine-17` - unknown; unknown

```console
$ docker pull maven@sha256:2d60d2e27d9bcd0540c11253c49eb6c32fb3f2c46905537e5fb6adc514f244df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4370811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b31f6904dceb92473c80819d42e4bcb927013b43eea6cbea72f2e6e584af294f`

```dockerfile
```

-	Layers:
	-	`sha256:94cad47af6d985f5f1feaf4ab7c5c5f2ac2a13495fb35ccb4d47f685d4c17715`  
		Last Modified: Thu, 17 Dec 2026 02:15:45 GMT  
		Size: 4.4 MB (4356144 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cf1ce5a5275524d470a104f92be5708ad7dc64959ce68d732b7c040bf2b6f094`  
		Last Modified: Thu, 17 Dec 2026 02:15:45 GMT  
		Size: 14.7 KB (14667 bytes)  
		MIME: application/vnd.in-toto+json
