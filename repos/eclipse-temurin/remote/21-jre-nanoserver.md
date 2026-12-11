## `eclipse-temurin:21-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:8d2cbfac8f2fd803961144541a6daa14b89a8c9b15f867f9b109a01576ce3320
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:21-jre-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:77287d000b3f4569b929444c2f31778f2c3aa862771be2b797d3c795cf8e560d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **249.9 MB (249884915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a39fc2727139e9ced43c574dc064e9d3081ec8f5d2600dd6e8d86c6039e1c77`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:37:56 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:37:56 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 11 Dec 2026 01:37:57 GMT
ENV JAVA_HOME=C:\openjdk-21
# Fri, 11 Dec 2026 01:37:57 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:38:00 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:38:01 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:38:10 GMT
COPY dir:e7ec17b3228d2154fea882605aa05efd76adab6dacc0520265504c36a1eea344 in C:\openjdk-21 
# Fri, 11 Dec 2026 01:38:14 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:70b93522c55491fc01622650f74388aa1de65da96617891bb00ddd70a0a5699f`  
		Last Modified: Fri, 11 Dec 2026 01:38:19 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d765154b12c5c7b95c2026d3e2e065b12721c76df22890d02e675eae72ea8e0e`  
		Last Modified: Fri, 11 Dec 2026 01:38:19 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d06914d9cd7a2c3b20c7932ddfb036e1bfd50876d0c58c7180224a1fa54c4715`  
		Last Modified: Fri, 11 Dec 2026 01:38:19 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9570941654dabcf483fc1b3fb90149d8a2aa2a4e72fbeee34f4affc76e225553`  
		Last Modified: Fri, 11 Dec 2026 01:38:18 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dc3ff2cf521261f240288f10684115fde3177de72a1182df17d31658c312fd19`  
		Last Modified: Fri, 11 Dec 2026 01:38:18 GMT  
		Size: 74.0 KB (73991 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:acf93430084801944af8cbd6a4c3ae630318a2c7ff959165f38dba75677351da`  
		Last Modified: Fri, 11 Dec 2026 01:38:18 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:85b7b6373da18dac69ad2ef335cb837455c4a83eb00a8590e7bbbc55e51e203f`  
		Last Modified: Fri, 11 Dec 2026 01:38:24 GMT  
		Size: 49.2 MB (49198344 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b62c6b5eba22956395e596367c0b293ad99139c590c0c59a74acc0b623111ebe`  
		Last Modified: Fri, 11 Dec 2026 01:38:18 GMT  
		Size: 112.9 KB (112914 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:21-jre-nanoserver` - windows version 10.0.20348.6019; amd64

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
