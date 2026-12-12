## `openjdk:28-ea-28-jdk-nanoserver`

```console
$ docker pull openjdk@sha256:e7f66d94a801480db10880c0d0224fda87c162affdeda68b22f9bdf27e87b4d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-28-jdk-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:26bc44520a67ecc59fe9cfc6e37a54abed0e84ed4f93cd4f95a7b0373bf8e761
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.5 MB (441544601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29bb1c2a12c41ccdb435e5c1c1dd0829aca01ac486fb251696fc715d8bc4aa3a`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Sat, 12 Dec 2026 00:15:44 GMT
SHELL [cmd /s /c]
# Sat, 12 Dec 2026 00:15:45 GMT
ENV JAVA_HOME=C:\openjdk-28
# Sat, 12 Dec 2026 00:15:45 GMT
USER ContainerAdministrator
# Sat, 12 Dec 2026 00:15:58 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Sat, 12 Dec 2026 00:15:59 GMT
USER ContainerUser
# Sat, 12 Dec 2026 00:15:59 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:17:14 GMT
COPY dir:06d29cca8fc8ee647e3df84eb83bb12461f20d7cb9f2e07877530b4c42b00cdc in C:\openjdk-28 
# Sat, 12 Dec 2026 00:17:23 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Sat, 12 Dec 2026 00:17:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:48cb8c9f0da227febe3d3a8960f6b6d838ed154d09d77aaebd5422fff6641d45`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:91763508c44b2eb9e340c834ed80974938b483fa510e5819e4a579bf07402afb`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ad66f76b2b11808e188da65332575ad1a049abd39531648ddc94b343dbd68f3f`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d7ac903573a41438ae3e45320f29e153b26cd725bec31859cf2570f9c7880ab8`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 71.8 KB (71809 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:743bbe82d168802fab5032334ff3bf01e9090e7df9a29251d4e7e173001aaa27`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 1.0 KB (1048 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ca36050f27a37841845629319cc9d0cd28acc669eddee0f1f9efbcee676ef077`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 1.0 KB (1013 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:11f33387e3e961dc8e4638224ac98d83b0569a2b079f7e5b8efbe2295eff435a`  
		Last Modified: Sat, 12 Dec 2026 00:17:42 GMT  
		Size: 240.9 MB (240859606 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3edb66cca22dca0e888d6db9f2cb3acc03716a2bc3c9b969c79fdceacff4cdbb`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 112.5 KB (112463 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0f70573f9d99fc963ef17a681a6d07a8b0508d9c3c5bee438b9366399534bb96`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-28-jdk-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:7efcc094cfdc5c73e3cd124926f3adeb1fa1e4f19548a7e73b29d6a74c2bdb75
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.7 MB (367680572 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:695020ed650b8a1c97dc9c631b39d38ffe66fcf9d0a8cd1534592097081ed238`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Sat, 12 Dec 2026 00:16:03 GMT
SHELL [cmd /s /c]
# Sat, 12 Dec 2026 00:16:04 GMT
ENV JAVA_HOME=C:\openjdk-28
# Sat, 12 Dec 2026 00:16:04 GMT
USER ContainerAdministrator
# Sat, 12 Dec 2026 00:16:18 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Sat, 12 Dec 2026 00:16:18 GMT
USER ContainerUser
# Sat, 12 Dec 2026 00:16:18 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:17:08 GMT
COPY dir:06d29cca8fc8ee647e3df84eb83bb12461f20d7cb9f2e07877530b4c42b00cdc in C:\openjdk-28 
# Sat, 12 Dec 2026 00:17:14 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Sat, 12 Dec 2026 00:17:14 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:118502e7f408a54a2b41afbe0bfd173553a7c7faf12c6e46990541d606c80018`  
		Last Modified: Sat, 12 Dec 2026 00:17:20 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:24481ea634f75ff1996d746d5774e751b954df89c03ba505c6a3f3f93c64802f`  
		Last Modified: Sat, 12 Dec 2026 00:17:20 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7bf1f85b813e0532df49acda514b536336b7af5f646ea87abdf55484a2e78aec`  
		Last Modified: Sat, 12 Dec 2026 00:17:20 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:13c3ed7d2aa6029d2d6c4b10c01b84405be5e4b7e720f2ed777c062010be72ef`  
		Last Modified: Sat, 12 Dec 2026 00:17:20 GMT  
		Size: 72.7 KB (72727 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:01210c4140cd23268da81493fd05bba8183a856fddca7e1c4e7a4998bd6a77c6`  
		Last Modified: Sat, 12 Dec 2026 00:17:18 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cf45edb20e9306e52bf0291272fb1e12043604e10a09c8296d3cc6d463e4a99b`  
		Last Modified: Sat, 12 Dec 2026 00:17:18 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b894ca39be55e5a0b6a8558b1486db349a7147e1f5eb9c75636fd6f80ad2c03d`  
		Last Modified: Sat, 12 Dec 2026 00:17:35 GMT  
		Size: 240.9 MB (240858718 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:91fe6a768d3d3dbe9206f0e32395bcb965c08a07b56c10485b99c0f97b9a1e18`  
		Last Modified: Sat, 12 Dec 2026 00:17:18 GMT  
		Size: 87.7 KB (87728 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fda4f2c1867f558e2b67f00ca050f502ba85e98fbf6188fa44541399954d7f69`  
		Last Modified: Sat, 12 Dec 2026 00:17:18 GMT  
		Size: 1.1 KB (1085 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
