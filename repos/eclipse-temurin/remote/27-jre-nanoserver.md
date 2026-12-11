## `eclipse-temurin:27-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:a46aefbc332be7d826bbbe783d72a001c9c3655a46f0644e63e478c0412225a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:27-jre-nanoserver` - windows version 10.0.26100.34034; amd64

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

### `eclipse-temurin:27-jre-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:de03b282c6de0f4db8f8905e56cdb82c90f234e0cd891caa030e0c0fa05668ae
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.2 MB (186158006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31ccd4c3320a20f9ccd95b429571626d255b16d0e87ffc76c885ecb1ac9dae21`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:38 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:33:06 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 01:33:06 GMT
ENV JAVA_HOME=C:\openjdk-27
# Fri, 11 Dec 2026 01:33:06 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:33:08 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:33:08 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:33:12 GMT
COPY dir:32e56c0ed25fea58f5226f134f9afd598e9aed7fba472cb0cc8ef1ee07ad8887 in C:\openjdk-27 
# Fri, 11 Dec 2026 01:33:15 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cdb7a762207136c7d90ce3cfbacf2106dfe78d984ba7e9af79a7c4eac9a77aa3`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dcd4a0dbf74ca4f735e542ceb0255b38db6b61cd2238a8955d409b3b4695716e`  
		Last Modified: Fri, 11 Dec 2026 01:33:21 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d8ffb33cf8975fbabd124762faa9f104c689a92e05560239951fa6b7256df941`  
		Last Modified: Fri, 11 Dec 2026 01:33:21 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e14a590641cd1c17b771a3e4a7f020c3e7aefd19add8c62634a7a6e150318c5`  
		Last Modified: Fri, 11 Dec 2026 01:33:19 GMT  
		Size: 1.1 KB (1072 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7d7d9e6ac83dbf74cec56fdf5880ae600515da493517ffca5fea7ac2e079aeb9`  
		Last Modified: Fri, 11 Dec 2026 01:33:19 GMT  
		Size: 77.6 KB (77618 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1eede6adbcb921a41c7370d9691163e52f8a77eb9b4e544f08ee05a1473f017a`  
		Last Modified: Fri, 11 Dec 2026 01:33:19 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8e30b54526599fd396a29fc2f127b09ead89dffebba41c8cf8edd97b22985ea9`  
		Last Modified: Fri, 11 Dec 2026 01:33:27 GMT  
		Size: 59.3 MB (59329526 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:471fa41569cfa465ea21009221e47605fa2c76cd1cbfecc8c62d45aa0286b9cf`  
		Last Modified: Fri, 11 Dec 2026 01:33:19 GMT  
		Size: 90.5 KB (90488 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
