## `eclipse-temurin:8u514-b01-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:1c60ce23590840cfdad2c14e9a0f8f403ead16de02e508bd58a385b56fe3e8ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:8u514-b01-jdk-nanoserver` - windows version 10.0.26100.34034; amd64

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

### `eclipse-temurin:8u514-b01-jdk-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:48986adc9db9f052157789cf495b92aad83bdfc45cc60a85fecd6ccb31f6939c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.8 MB (228820395 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37f804204f4cb67aceab7181de71514245ad88405a1a79ca18728ddf57daa9c9`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:23 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:31:23 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 01:31:24 GMT
ENV JAVA_HOME=C:\openjdk-8
# Fri, 11 Dec 2026 01:31:24 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:31:26 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:31:27 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:31:45 GMT
COPY dir:6d3980a5bf70eb71b97d122da163340862030eeaf63240d1bc6d3d4a116d5319 in C:\openjdk-8 
# Fri, 11 Dec 2026 01:31:48 GMT
RUN echo Verifying install ...     && echo javac -version && javac -version     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:113e2ac16564d01c52571558dad8b8dde10f68e80b823539e73b458f745b4930`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:33f4a68acda2a7b9e648caeab2acb78218e60b07ee126e2cc374f97120eb0b4c`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.1 KB (1078 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4635397c7816f1d189cb635ee36537e85206cb40f79c1ba17a08a038780f82ce`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7acb9ce77ac9b227a96c80ce18b757bd0f4fae57863166ba315c1623f4adbd27`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b71ae14aeadc6754f4b4e6bc0c63bb1f3bdde31c881272447ea7b0eebeb1801a`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 79.2 KB (79213 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9b302515d455cda2658bc5dcc5a1f3fa81b8e8faec93a1cf74cb26465dcbb24e`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 1.1 KB (1072 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2ec70ad7f01861e924d0e8acdb615d8c4bf15b9bb1c57ebae19bdc32a7ceb3a0`  
		Last Modified: Fri, 11 Dec 2026 01:31:59 GMT  
		Size: 102.0 MB (101980347 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bcdf5c3853e2f377ddc115e6641632dcf944e4d714b509c672fd5e547af23843`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 100.4 KB (100448 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
