## `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:c65bf6dca5aab2c8d4bff083079d66570cc321269101557ad011d00d15f510fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:17b62685bc710cf37fea5fcd43f8a50d1b2d71e691681f30b281aa5d02a89b5a
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.6 MB (302636058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5628de297a3e2d2f229afe99ff2c23eb105ef8edcb221652ade56639af95b076`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:36:31 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:36:32 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 01:36:32 GMT
ENV JAVA_HOME=C:\openjdk-8
# Fri, 11 Dec 2026 01:36:33 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:36:40 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:36:41 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:36:55 GMT
COPY dir:6d3980a5bf70eb71b97d122da163340862030eeaf63240d1bc6d3d4a116d5319 in C:\openjdk-8 
# Fri, 11 Dec 2026 01:37:00 GMT
RUN echo Verifying install ...     && echo javac -version && javac -version     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7196a53b847debf0c075e0cf02cbc68d3403719597a6564cc442e6259a900215`  
		Last Modified: Fri, 11 Dec 2026 01:37:05 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:63fbc5edf7fac3bc5b0e7be17c1f97cd9fa9e08751fc6bef0b08d058eef0157d`  
		Last Modified: Fri, 11 Dec 2026 01:37:05 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:82e9c0af2d83326853a967b993f8de0b93490c17341407e444b0a2669e77155a`  
		Last Modified: Fri, 11 Dec 2026 01:37:05 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4da4c0ab51aa09383ab86f8e31d164a07fbf3709cba6bb817c1cb2d11c0a5540`  
		Last Modified: Fri, 11 Dec 2026 01:37:04 GMT  
		Size: 1.1 KB (1089 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:944eed38699d785d9061bf79c4f56439f50daeae0a034cbd78d183049b1b1e36`  
		Last Modified: Fri, 11 Dec 2026 01:37:04 GMT  
		Size: 77.1 KB (77074 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5c9c827f6ced3f91ec67ce630484f8a42a808176dd7183fb6bbb5485f0209ceb`  
		Last Modified: Fri, 11 Dec 2026 01:37:04 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:988314127e213cf18eafebb28bed09687110fca3ffc1e851a031aea4b6aa1a10`  
		Last Modified: Fri, 11 Dec 2026 01:37:11 GMT  
		Size: 102.0 MB (101980796 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5b1738d36af80a24edbed86994202b62fe72dd124b80b13f7529a376e7a65a78`  
		Last Modified: Fri, 11 Dec 2026 01:37:04 GMT  
		Size: 78.5 KB (78478 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
