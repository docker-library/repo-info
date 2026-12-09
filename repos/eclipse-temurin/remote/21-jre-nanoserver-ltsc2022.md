## `eclipse-temurin:21-jre-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:34fd2b3f9063c4e2a55a93fd5d51723081be3dc6fc99990b7a8eca0be039433c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:21-jre-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:76e6c8db8a42e3c9d639a372379f3bd3d2b28a088c971ecdce0cdfa9123dda3b
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.0 MB (176025037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fef87143ce345bc6f8704fd513bdb6b9cbe7f6cdaea68f8bc835f563ead451b`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:38 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:55 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 08 Dec 2026 23:14:56 GMT
ENV JAVA_HOME=C:\openjdk-21
# Tue, 08 Dec 2026 23:14:56 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:59 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:59 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:03 GMT
COPY dir:e7ec17b3228d2154fea882605aa05efd76adab6dacc0520265504c36a1eea344 in C:\openjdk-21 
# Tue, 08 Dec 2026 23:15:06 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:794817309fec2fd15adc06b1ee08ec83393e7897c5b7989e6b71ba4a9f1beb19`  
		Last Modified: Tue, 08 Dec 2026 22:50:59 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:145ffb369bfb8533ba5b0bcb6cdb2a0ef4d848f4cf5c81560164ca286d1af3bc`  
		Last Modified: Tue, 08 Dec 2026 23:15:11 GMT  
		Size: 1.1 KB (1074 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:78d4d69723698ce2a76c540c70106d71a91860ae3aace809bb03517d59c431db`  
		Last Modified: Tue, 08 Dec 2026 23:15:11 GMT  
		Size: 1.1 KB (1060 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6cbdf3fd24893dedd5e06e1dad95f19ba3ddedf19502a0e32735e9b94231283a`  
		Last Modified: Tue, 08 Dec 2026 23:15:10 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0059dfa2731b4b992e43c996cc9d9dc32f6385ed5839e548440c9a5a4cd0ca7e`  
		Last Modified: Tue, 08 Dec 2026 23:15:10 GMT  
		Size: 74.5 KB (74547 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1c27a84c2c4e544229f22a9b04e66d8c831b569ef044ce6e9ef91e2f9387844a`  
		Last Modified: Tue, 08 Dec 2026 23:15:10 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f9c74bc51071f78c882fce0a048ee585f1f300b3b9a1641abc6e2fa7d4eb753f`  
		Last Modified: Tue, 08 Dec 2026 23:15:15 GMT  
		Size: 49.2 MB (49197830 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dbb905fa6708af842985e0fa65ee5661ace0e371862c8f581a0544c720145eb7`  
		Last Modified: Tue, 08 Dec 2026 23:15:10 GMT  
		Size: 91.0 KB (90976 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
