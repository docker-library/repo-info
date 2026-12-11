## `eclipse-temurin:17-jre-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:b14b251318c938d70e4e38ab3fe8354fb105812fa3649527d3080cb69ee58f95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:17-jre-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:aa47a828b24b016505e9087b14fb4bac0bf379d4e43c2106517def3784020dd1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.8 MB (170782540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c5b9a954027905b52f3f99198a5d8d5a970c919c66c189c2f9ea15d75fc4fba`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:44 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:31:44 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Fri, 11 Dec 2026 01:31:45 GMT
ENV JAVA_HOME=C:\openjdk-17
# Fri, 11 Dec 2026 01:31:46 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:31:49 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:31:50 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:32:03 GMT
COPY dir:c1db964b9d9ad1cdad7b409fe6124744d4508a84df92d4def751b6d48c636c0f in C:\openjdk-17 
# Fri, 11 Dec 2026 01:32:07 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:763043ef21092acb53075d1bd2a0cce3abefb22cd3a2a3cee9e87a69ad5acaca`  
		Last Modified: Fri, 11 Dec 2026 01:32:13 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:152802122d5fb6d8d50890b93ef914f045948413ba5e1273f89258232b328884`  
		Last Modified: Fri, 11 Dec 2026 01:32:13 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eb416625b36f14c95989edc0db3e38f8bdd202d73a8cfc6028ee7f37261db7bc`  
		Last Modified: Fri, 11 Dec 2026 01:32:13 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:03c79178559ace79777ab339e63fdb132cd07cad16509e9c8cacbbce158443af`  
		Last Modified: Fri, 11 Dec 2026 01:32:11 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:387b31abddfb638975d47b0ebfe590893e53fb158bfc7c5519f751ccc0ca2c58`  
		Last Modified: Fri, 11 Dec 2026 01:32:11 GMT  
		Size: 79.0 KB (79026 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:47b0523913cd5c4cf4f82f0536685a96eca5f4cb7c12d89b472edaba301f4556`  
		Last Modified: Fri, 11 Dec 2026 01:32:11 GMT  
		Size: 1.1 KB (1065 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7356a069d8a945494b9e46bb200d737fde5cbfa3ef1f891c43242b862ce5f4a1`  
		Last Modified: Fri, 11 Dec 2026 01:32:16 GMT  
		Size: 43.9 MB (43935961 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:34ac0dbca369cc41b6060328bb58fa04a88c8f9437fbb8021e694e6103ea3fc9`  
		Last Modified: Fri, 11 Dec 2026 01:32:11 GMT  
		Size: 107.2 KB (107201 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
