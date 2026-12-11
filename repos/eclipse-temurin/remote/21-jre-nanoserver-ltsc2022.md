## `eclipse-temurin:21-jre-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:f999dcd7429bb04829ac9acf377f5a9b63ae37a2c8d4d01ba44f9d91e2b5e769
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:21-jre-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:f96c928878a216a4133deab6666a544847bfab2ab6b8635756ca61130a61a0c3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.0 MB (176027261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2623d897d23886c3864863a0348c594771cde99cd9d53264ebae12987ab74d1`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:38 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:32:21 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 11 Dec 2026 01:32:22 GMT
ENV JAVA_HOME=C:\openjdk-21
# Fri, 11 Dec 2026 01:32:22 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:32:24 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:32:24 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:32:28 GMT
COPY dir:e7ec17b3228d2154fea882605aa05efd76adab6dacc0520265504c36a1eea344 in C:\openjdk-21 
# Fri, 11 Dec 2026 01:32:31 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cdb7a762207136c7d90ce3cfbacf2106dfe78d984ba7e9af79a7c4eac9a77aa3`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:da44cfb0ba4cfaafa5403eb7139fe06e9286e87a9632670c35b3837806eb072d`  
		Last Modified: Fri, 11 Dec 2026 01:32:36 GMT  
		Size: 1.1 KB (1081 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:08e9b2e1b6fae07a07000ecdd612ad5322085f6650cae10784ba0fbfe11e3107`  
		Last Modified: Fri, 11 Dec 2026 01:32:36 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6377360df9d04d8eee45a28353b3229e297b7d6b9cd30f86f5c28b163b53ab81`  
		Last Modified: Fri, 11 Dec 2026 01:32:35 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b2327dee2d327f9b2f1291fab8250a003dd9eda06b1ac0d9f50d73eb858d8b88`  
		Last Modified: Fri, 11 Dec 2026 01:32:35 GMT  
		Size: 77.7 KB (77743 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a1de3bd096a5cb4458f18f285b83547fe2859ad9ef9ceec2cb092224a3a5635`  
		Last Modified: Fri, 11 Dec 2026 01:32:35 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:57e1dabe164b9ec78db56cdf955d4a4f4da3060110231c9ca3e1f61842d9689f`  
		Last Modified: Fri, 11 Dec 2026 01:32:41 GMT  
		Size: 49.2 MB (49198206 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8791c73062a979497b36305c616f04bfef181bc9e98b82a7f238b5ed99de9483`  
		Last Modified: Fri, 11 Dec 2026 01:32:35 GMT  
		Size: 90.9 KB (90922 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
