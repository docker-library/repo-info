## `eclipse-temurin:27-jre-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:254dd201b80971ade37d1ec8287ae453dfdb8f4d99e760be1549345b028b513e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `eclipse-temurin:27-jre-nanoserver-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:e58a5f8b4f7bea1570cba5da5b060c9a1cdaa433f2f568d62ea03c841ffed799
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **260.0 MB (260017561 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6145f06d41c32e48e5bb26e6bb55d9a325341de45b298c226dd5c7cb857ac414`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:36:31 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:38:27 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 01:38:27 GMT
ENV JAVA_HOME=C:\openjdk-27
# Fri, 11 Dec 2026 01:38:27 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:38:29 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:38:29 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:38:41 GMT
COPY dir:32e56c0ed25fea58f5226f134f9afd598e9aed7fba472cb0cc8ef1ee07ad8887 in C:\openjdk-27 
# Fri, 11 Dec 2026 01:38:44 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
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
	-	`sha256:35cd0b1872b7f933c80cc8c2302507da640e6c90c20ff0dcd21607cb3e195265`  
		Last Modified: Fri, 11 Dec 2026 01:38:49 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fbae474810fe0ee260769e9405fc441c132dde9c8197b7527982a6e744111da4`  
		Last Modified: Fri, 11 Dec 2026 01:38:49 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0d2f0c1f11b8834dc681ab25199f24d37361bbea205fcab41a1497ff36c12ee8`  
		Last Modified: Fri, 11 Dec 2026 01:38:48 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b18f1cede18f26758d69dbcbbcf4fed5c83083722b19acc92e67f639a3207550`  
		Last Modified: Fri, 11 Dec 2026 01:38:48 GMT  
		Size: 76.8 KB (76788 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0823a8c2ef6eed024f396145b92585e53c1e2886d672def08fcaca3d30c0d7b3`  
		Last Modified: Fri, 11 Dec 2026 01:38:48 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9dcbce5b597f438fddfa26be71bc15f37256cf23622fd742af00b9a344aedd82`  
		Last Modified: Fri, 11 Dec 2026 01:38:55 GMT  
		Size: 59.3 MB (59329259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0ee4dc6673cd7ab3a3152eaf3825c4cd59c6b5459f5722e19cf907f7cde55a58`  
		Last Modified: Fri, 11 Dec 2026 01:38:48 GMT  
		Size: 111.9 KB (111911 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
