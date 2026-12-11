## `eclipse-temurin:8u514-b01-jre-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:a7e87bbd435985ceec8a2e560f207a7c3ad96c1467b11f538b0fd4f8ae04b253
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:8u514-b01-jre-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:087f65729ce8fb1ae6feaa4fe70f3868ec8007b1bd5679b4a5b2f81eb837728c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.9 MB (166853591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:faab06d1c83a4755aa708aee40ed79c11e907c15c43c914d7550d95c8bfa55b8`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:29 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:31:29 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 01:31:30 GMT
ENV JAVA_HOME=C:\openjdk-8
# Fri, 11 Dec 2026 01:31:30 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:31:32 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:31:32 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:31:35 GMT
COPY dir:96cc649d09d07492aeea9fff73c7de3bda12eb86fdba1c2490cec483cac5db23 in C:\openjdk-8 
# Fri, 11 Dec 2026 01:31:38 GMT
RUN echo Verifying install ...     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a36b52fe5f9c9d0b4e755cdbb5a5db567c792a4fd321e93c14ef60107745e1ed`  
		Last Modified: Fri, 11 Dec 2026 01:31:43 GMT  
		Size: 1.1 KB (1081 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:452d20e74781b94efcf77bc0dd265f07661c6cf47b25bf3714666ba9aec7c00c`  
		Last Modified: Fri, 11 Dec 2026 01:31:43 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fcbdcab76fcefd8cc3182d4e76d8ec35e1243cb0e909e7ef05e5726cabbeb436`  
		Last Modified: Fri, 11 Dec 2026 01:31:43 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2c5b5bf76d74ab8dd2c6ef3b5a62664a131a7177a49ef5ba05a84b42f37d4cf4`  
		Last Modified: Fri, 11 Dec 2026 01:31:42 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:732fb2085ef3f1ae4493effc2f3a3f4e8ab3320e4c69766a1aee180428a630f6`  
		Last Modified: Fri, 11 Dec 2026 01:31:42 GMT  
		Size: 77.9 KB (77910 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b47fab6e286045cd1754eaeb7a3cae44abb61a3a6ce1492935e1f3c12a68027`  
		Last Modified: Fri, 11 Dec 2026 01:31:42 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1f2ee3cd243051f7d86e2fd42b582a6d2527b682ffd07979c2b71bad2408d0d5`  
		Last Modified: Fri, 11 Dec 2026 01:31:45 GMT  
		Size: 40.0 MB (40024585 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cc4589c1a2f24304b630d89b08380156f1ef4f21473b9ee9df98383c24dd639a`  
		Last Modified: Fri, 11 Dec 2026 01:31:42 GMT  
		Size: 90.8 KB (90757 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
