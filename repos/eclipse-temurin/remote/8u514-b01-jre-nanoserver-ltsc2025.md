## `eclipse-temurin:8u514-b01-jre-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:baf94bd633ea9dd6899451f31ad7cd808b2a37d1808ce27f88cbe83b1c76573f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `eclipse-temurin:8u514-b01-jre-nanoserver-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:5e58db4365e3e654a0a5de2235847d22d364b692d5977f5597abda7626aee3f8
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.7 MB (240708619 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:339c53990ae6b782179e564cf1e8800c712f45c51d4278c22883c9b7253cd7b0`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:37:22 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:37:22 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 01:37:23 GMT
ENV JAVA_HOME=C:\openjdk-8
# Fri, 11 Dec 2026 01:37:23 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:37:31 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:37:31 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:37:41 GMT
COPY dir:96cc649d09d07492aeea9fff73c7de3bda12eb86fdba1c2490cec483cac5db23 in C:\openjdk-8 
# Fri, 11 Dec 2026 01:37:47 GMT
RUN echo Verifying install ...     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b74776c84ec3453d7f5f76f7a6cadc6f77ccad4cc67a477999500d8922f60e9c`  
		Last Modified: Fri, 11 Dec 2026 01:37:54 GMT  
		Size: 1.1 KB (1086 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b50681bdaf4d5b95d22545f0f1a40577eb01d78cfb957f2dd964c9c71db48a02`  
		Last Modified: Fri, 11 Dec 2026 01:37:53 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3f974770192ffdd2a390261e216777b68ea870f035905d520c47256c3d1fbf8a`  
		Last Modified: Fri, 11 Dec 2026 01:37:53 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:21232f7d5344c667a4eb49e0727dbbdd20050b7f99a878734077a4a461f1134e`  
		Last Modified: Fri, 11 Dec 2026 01:37:52 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a5a553734bd817e0fb4c3aa344c2a6bc49c9a9345657746587c1eaaba6973889`  
		Last Modified: Fri, 11 Dec 2026 01:37:52 GMT  
		Size: 71.9 KB (71919 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1ce4ea703cabe2a08533a8a11aa24ebf3d88118979e422765039fbfbc8caf6bd`  
		Last Modified: Fri, 11 Dec 2026 01:37:52 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d09a8db8808e2ccb7a868959d714b2c2e5aaf49d359a4757048a7b761b96bcae`  
		Last Modified: Fri, 11 Dec 2026 01:37:56 GMT  
		Size: 40.0 MB (40024498 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2be6422f735157653a3643c4d8c4771b76490b839f4d96877c415540b3091c5d`  
		Last Modified: Fri, 11 Dec 2026 01:37:52 GMT  
		Size: 112.5 KB (112457 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
