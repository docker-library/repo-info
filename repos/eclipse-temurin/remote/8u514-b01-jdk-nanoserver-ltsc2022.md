## `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:67bed6095de1df1ba842cd7f39ffdebe32a11aa9dc5c6c8b750cd7a45b0b8566
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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
