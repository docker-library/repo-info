## `eclipse-temurin:27-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:89f7dd6c397e27ec705246e01065bca42e9317b51c15e49684a3559943361af2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:27-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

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
