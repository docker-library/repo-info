## `eclipse-temurin:27-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:a60305af2ccb657eb06c9306fd3931c9dcedbccd93a83537425255856b5d2270
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:27-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:f30a3de4c3c285fd6006a1e92dab16fca14b5d40c7c47d4ff0d397a786317762
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **266.6 MB (266596803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cccfe45488bb8548f5d390db8c9161406e047dacf0d6c39e597ebfa630d5a5f7`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:41 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:15:30 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 08 Dec 2026 23:15:30 GMT
ENV JAVA_HOME=C:\openjdk-27
# Tue, 08 Dec 2026 23:15:30 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:15:32 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:15:33 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:42 GMT
COPY dir:ecb32b2ebe47c43ddc1d30eb99277ed5b2ecc40f33f418ad6260a072976c4945 in C:\openjdk-27 
# Tue, 08 Dec 2026 23:15:46 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 23:15:46 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:32ae17b027822ad556f678f08ec90921fe6fecd0d5c1326193cc5e2b45ee170e`  
		Last Modified: Tue, 08 Dec 2026 22:51:03 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0c8eedeba4df4a90a36a67f138d9715c1c66839a9b4d67b2e7d91853c4160392`  
		Last Modified: Tue, 08 Dec 2026 23:15:52 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f1d30a9f25219e9a4c2b5c99704b23a7870374ecf52819bdc394a39fc22ffdb`  
		Last Modified: Tue, 08 Dec 2026 23:15:52 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:86a0389e9354d5e6a430d7526977c70663bcecfbb93e2bd06b07bafc717765d6`  
		Last Modified: Tue, 08 Dec 2026 23:15:52 GMT  
		Size: 1.1 KB (1079 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4203b114d9526abb8a303c9f5500baf458e930dffcc4461c17b077919ff3879d`  
		Last Modified: Tue, 08 Dec 2026 23:15:50 GMT  
		Size: 77.1 KB (77104 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f13c0690dc50e546056626cb6f608b04197e345310d6e465a7f84e70bf88038`  
		Last Modified: Tue, 08 Dec 2026 23:15:50 GMT  
		Size: 1.1 KB (1082 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b4256bc10ecb62cabb67136317446f95e29d3cf74fd340025afcfb7380d8a3ad`  
		Last Modified: Tue, 08 Dec 2026 23:16:01 GMT  
		Size: 139.7 MB (139749619 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a0707efbddcd938ace49c3922af9ff8d0c737eb16136c8fd6c8c312e7d94a2d7`  
		Last Modified: Tue, 08 Dec 2026 23:15:50 GMT  
		Size: 107.3 KB (107329 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d7aa1aee7c36ad7c71ae8e5730bf8954c587bccf61699895ba992295b371d97b`  
		Last Modified: Tue, 08 Dec 2026 23:15:50 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
