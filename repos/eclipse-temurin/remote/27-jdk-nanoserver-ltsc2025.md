## `eclipse-temurin:27-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:8aba53e25b97cbc9d333c5bab1e5ec40a5bbe0e19948dea5b98b5da0e7d9d4a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `eclipse-temurin:27-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:fd25d0d04985d59a3cf2f128a6130edd778168b31f450f66f27a783976a12a64
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.4 MB (340435582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:114a422afcad2285f1eeb2938507a59eeeebb63ee55d6e6e7ed137c48218b0a3`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:36:44 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:38:28 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 01:38:29 GMT
ENV JAVA_HOME=C:\openjdk-27
# Fri, 11 Dec 2026 01:38:29 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:38:31 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:38:31 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:38:42 GMT
COPY dir:ecb32b2ebe47c43ddc1d30eb99277ed5b2ecc40f33f418ad6260a072976c4945 in C:\openjdk-27 
# Fri, 11 Dec 2026 01:38:46 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Fri, 11 Dec 2026 01:38:47 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2f70e8e44b6a5579a6717c31b75162584f2124842932c2289146bce63f8906e9`  
		Last Modified: Fri, 11 Dec 2026 01:37:16 GMT  
		Size: 1.0 KB (1033 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:df55b478695b0f59b6f19f48f923568d4d2ef8f8f9f117069a5badf7e2eb9e91`  
		Last Modified: Fri, 11 Dec 2026 01:38:52 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e2415aa4ad4a426bdfc76c218170fbad347027f6215d9dac21216a6654cbc55d`  
		Last Modified: Fri, 11 Dec 2026 01:38:52 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:38ba2efe5642d430cb4715b74b93124dd43f15a612adc43d30d5dc261398daa9`  
		Last Modified: Fri, 11 Dec 2026 01:38:52 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8b3f0f9e383cbbc2a91bc25b5b3847528f351f0664b83540f08e2e017b5872de`  
		Last Modified: Fri, 11 Dec 2026 01:38:51 GMT  
		Size: 72.1 KB (72070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:41b4157af3b4581366f6456aff2eb01b139e8f18f0af4c385bd877282c970dfb`  
		Last Modified: Fri, 11 Dec 2026 01:38:51 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:da88d2d3e0879f59e5b569178d0db47a7beb2b01ca5f8f375884c1367d33eb21`  
		Last Modified: Fri, 11 Dec 2026 01:39:01 GMT  
		Size: 139.8 MB (139750149 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e6e2aa31f6423f3e7419836b36de4d30d4b4526cfc4b98a763b2815b4e4bad73`  
		Last Modified: Fri, 11 Dec 2026 01:38:51 GMT  
		Size: 112.6 KB (112639 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0705a05780a31008e5caea2cff57918e0dfdd11891eeebf20e90cac4bfc8a5dd`  
		Last Modified: Fri, 11 Dec 2026 01:38:51 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
