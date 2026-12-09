## `eclipse-temurin:21-jre-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:55e1f239fa0d453adb1ee1913ce72d3579180819439a16ad94ed1e3cd395ddd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:21-jre-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:2e86f9279de1f3cfd6da880bff21546306b6250142705faa09b8fe6128a420b2
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **249.8 MB (249838952 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da9fc27c2049199434f4b9f3a327fbbcdca9c8aeb56ac45f1c60907175598ed1`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:48 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:56:49 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 08 Dec 2026 22:56:50 GMT
ENV JAVA_HOME=C:\openjdk-21
# Tue, 08 Dec 2026 22:56:51 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:56:56 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:56:56 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:57:03 GMT
COPY dir:e7ec17b3228d2154fea882605aa05efd76adab6dacc0520265504c36a1eea344 in C:\openjdk-21 
# Tue, 08 Dec 2026 22:57:06 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5ecd2534f9dba78cf7665ca167e86a2d790c8988adc5b468625e63c9e1b96b51`  
		Last Modified: Tue, 08 Dec 2026 22:57:12 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:48d3b2172fe06207ce50f172f4a4dd71d9711b7df92594fa31c735b3c499bbdc`  
		Last Modified: Tue, 08 Dec 2026 22:57:12 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:82d745eaebdb675e7b73841f4c18fb89531c58fef42337c06807cc7e60fd11fe`  
		Last Modified: Tue, 08 Dec 2026 22:57:12 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0ee652b59dfbaf223a2b6982591a2598c65740861ef44cbd17ce13d96c87b1cd`  
		Last Modified: Tue, 08 Dec 2026 22:57:10 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fb4cdafb1ecfaaafb492eb3b31e8db66dfe3a8cc6487341e96a1d2eb9845085b`  
		Last Modified: Tue, 08 Dec 2026 22:57:10 GMT  
		Size: 70.1 KB (70105 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:807b7b3b9c4d4e8fa5aa700cb677985b5f5a3bc767620bb73ebf83633c448353`  
		Last Modified: Tue, 08 Dec 2026 22:57:10 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eca7f02ffe214d030c16c55e8518a1a0b56f6151824973d68fae371086c31636`  
		Last Modified: Tue, 08 Dec 2026 22:57:16 GMT  
		Size: 49.2 MB (49198664 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5a2ff13a389f0437a5601b188fb300a148c8ee3fb708e69abf59148e181d47a1`  
		Last Modified: Tue, 08 Dec 2026 22:57:10 GMT  
		Size: 84.8 KB (84819 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
