## `eclipse-temurin:21-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:d9b172a150fd4ab2efaee4b3f0d31f07dad4f4e2eaf02c4d4c03f28f6426f6d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:21-jre-nanoserver` - windows version 10.0.26100.34029; amd64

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

### `eclipse-temurin:21-jre-nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:76e6c8db8a42e3c9d639a372379f3bd3d2b28a088c971ecdce0cdfa9123dda3b
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.0 MB (176025037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fef87143ce345bc6f8704fd513bdb6b9cbe7f6cdaea68f8bc835f563ead451b`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:38 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:55 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 08 Dec 2026 23:14:56 GMT
ENV JAVA_HOME=C:\openjdk-21
# Tue, 08 Dec 2026 23:14:56 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:59 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:59 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:03 GMT
COPY dir:e7ec17b3228d2154fea882605aa05efd76adab6dacc0520265504c36a1eea344 in C:\openjdk-21 
# Tue, 08 Dec 2026 23:15:06 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:794817309fec2fd15adc06b1ee08ec83393e7897c5b7989e6b71ba4a9f1beb19`  
		Last Modified: Tue, 08 Dec 2026 22:50:59 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:145ffb369bfb8533ba5b0bcb6cdb2a0ef4d848f4cf5c81560164ca286d1af3bc`  
		Last Modified: Tue, 08 Dec 2026 23:15:11 GMT  
		Size: 1.1 KB (1074 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:78d4d69723698ce2a76c540c70106d71a91860ae3aace809bb03517d59c431db`  
		Last Modified: Tue, 08 Dec 2026 23:15:11 GMT  
		Size: 1.1 KB (1060 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6cbdf3fd24893dedd5e06e1dad95f19ba3ddedf19502a0e32735e9b94231283a`  
		Last Modified: Tue, 08 Dec 2026 23:15:10 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0059dfa2731b4b992e43c996cc9d9dc32f6385ed5839e548440c9a5a4cd0ca7e`  
		Last Modified: Tue, 08 Dec 2026 23:15:10 GMT  
		Size: 74.5 KB (74547 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1c27a84c2c4e544229f22a9b04e66d8c831b569ef044ce6e9ef91e2f9387844a`  
		Last Modified: Tue, 08 Dec 2026 23:15:10 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f9c74bc51071f78c882fce0a048ee585f1f300b3b9a1641abc6e2fa7d4eb753f`  
		Last Modified: Tue, 08 Dec 2026 23:15:15 GMT  
		Size: 49.2 MB (49197830 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dbb905fa6708af842985e0fa65ee5661ace0e371862c8f581a0544c720145eb7`  
		Last Modified: Tue, 08 Dec 2026 23:15:10 GMT  
		Size: 91.0 KB (90976 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
