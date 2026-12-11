## `eclipse-temurin:21-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:049086e5f42f5497dc786d2bdd38417a6fb807c4dd20f9fe1303604e8b4b1dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `eclipse-temurin:21-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:53f91f29e1fad892b50f731bfaa04ade24ba3fed35e019edb8f54a61255c4a97
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **402.9 MB (402924538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a894ec44b63931489ac4b589b02cce50a76e8de6fae255f124a492f69f4e63`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:38:21 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:38:22 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 11 Dec 2026 01:38:22 GMT
ENV JAVA_HOME=C:\openjdk-21
# Fri, 11 Dec 2026 01:38:22 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:38:28 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:38:28 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:38:47 GMT
COPY dir:8d8c3d3e7104bf534f1d71b0f54aee8421122fdb6bdcc0228e5c60177d5ab117 in C:\openjdk-21 
# Fri, 11 Dec 2026 01:38:54 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Fri, 11 Dec 2026 01:38:54 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9baf9ac76184ecca237f8c70544bfd668c80a5416f615fcf2fc9a6eefedba472`  
		Last Modified: Fri, 11 Dec 2026 01:39:00 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:31199ec732a2fcd6c5624ce9a61385425418ca9f4c205f81ab388ee3cd245448`  
		Last Modified: Fri, 11 Dec 2026 01:39:00 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9ff50e3764ff9226db0dd5d433f46181988c63a50b5aa092f96be5a03e5cb73a`  
		Last Modified: Fri, 11 Dec 2026 01:39:00 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aa7b98b32fb51f026eec0555201afb7db40694156f1855970b6730d89aaee550`  
		Last Modified: Fri, 11 Dec 2026 01:39:00 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:210dc7159b809545411a877370b7d1af4827f85a31c7d304e79b48609c06c2b4`  
		Last Modified: Fri, 11 Dec 2026 01:38:58 GMT  
		Size: 71.0 KB (70955 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2e3cd7283c85d6bd1e2d58f5422110bc7a2a1b56e013e2a6bd34f21574d0e724`  
		Last Modified: Fri, 11 Dec 2026 01:38:58 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:faced87cc91bb2b6ff7a5138df24aaf3afe7fa9d3e68daf75395e3f19f3ff3c8`  
		Last Modified: Fri, 11 Dec 2026 01:39:10 GMT  
		Size: 202.2 MB (202249254 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:df27d7bd1b66c5df9070dd9311c36ec11e2a6ffad63448884a3804a8e0fdd758`  
		Last Modified: Fri, 11 Dec 2026 01:38:58 GMT  
		Size: 103.7 KB (103664 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:739f6815e1345c1e15cd4c985627108519d14495ef1d3fe092c7032016418040`  
		Last Modified: Fri, 11 Dec 2026 01:38:58 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
