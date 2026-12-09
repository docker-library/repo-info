## `eclipse-temurin:27-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:3336c1cd70baafe24c31469ac48fbc8d03ad3552261f6a5d5d4ec0c1cbc87e25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:27-jdk-nanoserver` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:0a05fa636e48a020c1246e599dc3edf83732c544e6b88ddc82e7c9b6f342ef02
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.4 MB (340390185 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21759932b93331828aff6a0ca978dd261ae1f503e0585847d8947db23d96166e`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 23:14:45 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:46 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 08 Dec 2026 23:14:46 GMT
ENV JAVA_HOME=C:\openjdk-27
# Tue, 08 Dec 2026 23:14:47 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:52 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:53 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:05 GMT
COPY dir:ecb32b2ebe47c43ddc1d30eb99277ed5b2ecc40f33f418ad6260a072976c4945 in C:\openjdk-27 
# Tue, 08 Dec 2026 23:15:09 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 23:15:10 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:91fff01e293db2af086d25475ab7717a848afd2e5a6b54e7ebf8fd9dfd98dc31`  
		Last Modified: Tue, 08 Dec 2026 23:15:15 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6337033578edbb2480481a2684131f35f3fc8939c521b950c67389b3c87b9092`  
		Last Modified: Tue, 08 Dec 2026 23:15:16 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:865dec7e97cf1264df59dfa92bc63a2021a60e3e41884bde541fb26a3c497a79`  
		Last Modified: Tue, 08 Dec 2026 23:15:15 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d14ac6731bc8c8df070a8f0096125db820155446c53a9b7cab5c09c49a153009`  
		Last Modified: Tue, 08 Dec 2026 23:15:15 GMT  
		Size: 1.0 KB (1036 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:81f6aa3d0a293979ba59be6535bba0d093fce1570c6657971ae307c229e077b7`  
		Last Modified: Tue, 08 Dec 2026 23:15:14 GMT  
		Size: 70.3 KB (70289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:92bfd969f166d6989a47acb6c9a32fc8b945ecf55860092144d7fc130a5644eb`  
		Last Modified: Tue, 08 Dec 2026 23:15:14 GMT  
		Size: 1.0 KB (1048 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:da8e5c13dbdec7e3ebf9b1618407a60783ecb7dce366533e93fc597816f1928b`  
		Last Modified: Tue, 08 Dec 2026 23:15:24 GMT  
		Size: 139.7 MB (139749963 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f5c11286a95c92eda7d9d8429d2ee17625bad0e5e7056d86a3b57b269f2863de`  
		Last Modified: Tue, 08 Dec 2026 23:15:14 GMT  
		Size: 83.4 KB (83429 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f742eb39f12dcd47c55ed3f032a483f31b2300da2f16b03ed0b8b2cc6e2bd598`  
		Last Modified: Tue, 08 Dec 2026 23:15:14 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:27-jdk-nanoserver` - windows version 10.0.20348.6016; amd64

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
