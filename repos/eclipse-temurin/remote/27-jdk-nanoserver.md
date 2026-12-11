## `eclipse-temurin:27-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:49606822213a2d0e03d60f54723a19d856926af46119142968d5ec366c8c03df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:27-jdk-nanoserver` - windows version 10.0.26100.34034; amd64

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

### `eclipse-temurin:27-jdk-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:43d03c884e520aa67d5cf2956f55f20e5da339a16a23e62444ed8042e8645ab5
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **266.6 MB (266630800 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b190bbacb7506485aacd085b3e74748848e6f090dfe08974b4c25dddec1cabb0`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:44 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:32:45 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 01:32:46 GMT
ENV JAVA_HOME=C:\openjdk-27
# Fri, 11 Dec 2026 01:32:46 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:32:48 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:32:49 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:33:14 GMT
COPY dir:ecb32b2ebe47c43ddc1d30eb99277ed5b2ecc40f33f418ad6260a072976c4945 in C:\openjdk-27 
# Fri, 11 Dec 2026 01:33:21 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Fri, 11 Dec 2026 01:33:21 GMT
CMD ["jshell"]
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
	-	`sha256:05240c901b600dc0d137ef257eccb590504eac7a8e8d98ba6aea856d3b5e7aa2`  
		Last Modified: Fri, 11 Dec 2026 01:33:27 GMT  
		Size: 1.0 KB (1025 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d54d6efa9d49071104fdfe55ef8487bb6108069142572ad995c37aa3b9a8306a`  
		Last Modified: Fri, 11 Dec 2026 01:33:27 GMT  
		Size: 1.1 KB (1064 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:70a7cc458fa6cb1b9946a759a71f28e4738df768deb50a90caea958bcad3a9a1`  
		Last Modified: Fri, 11 Dec 2026 01:33:26 GMT  
		Size: 1.1 KB (1078 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4675c34cd8c56a6f6174e54053babd1620a0c52d2dd08d7d4d95b03dc71d76c4`  
		Last Modified: Fri, 11 Dec 2026 01:33:25 GMT  
		Size: 76.8 KB (76837 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b76b305eebc69f603769d21821705399d75d1362ec055d0c47cda1fb7409089e`  
		Last Modified: Fri, 11 Dec 2026 01:33:25 GMT  
		Size: 1.0 KB (1026 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:47383c1ffb1f6ebdad334c8ce2c0c80233858cca57ea86cf46ad370ef57a6051`  
		Last Modified: Fri, 11 Dec 2026 01:33:35 GMT  
		Size: 139.8 MB (139750068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:28c87758b52dc04b9365a51f610a9284caa104c1b0fde59a1979b9b0ea4e4fd4`  
		Last Modified: Fri, 11 Dec 2026 01:33:25 GMT  
		Size: 142.5 KB (142495 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fec087cf71aaded737c9dd0f1cb5dece3264835b2dbe784af9d13a8763db94ca`  
		Last Modified: Fri, 11 Dec 2026 01:33:25 GMT  
		Size: 1.1 KB (1082 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
