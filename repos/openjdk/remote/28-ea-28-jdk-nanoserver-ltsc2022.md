## `openjdk:28-ea-28-jdk-nanoserver-ltsc2022`

```console
$ docker pull openjdk@sha256:f59a3642c0a18ed9a38d6d5acf02077bc19e5431d18243c9e4ba9856793509de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-28-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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
