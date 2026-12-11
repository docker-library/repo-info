## `eclipse-temurin:27-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:eda0116dd080d609501240015788767994e3e8ae26f137e1490fdb2b1d046f94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:27-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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
