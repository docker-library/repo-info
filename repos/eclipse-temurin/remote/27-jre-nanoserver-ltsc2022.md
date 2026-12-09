## `eclipse-temurin:27-jre-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:e6538cf14adc4e1f4f8dd418ef6278157d3a310fb9e22e72508c6ce168138d09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:27-jre-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:96beed88150eb457311ef955759246792990702e7c83dac85c9dac9d18fd25ae
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.2 MB (186159400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41f7081256cdce0f0eb908b9be194485472bbc76a4cf24c31ddfc9ba4ce62df7`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:38 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:15:40 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 08 Dec 2026 23:15:40 GMT
ENV JAVA_HOME=C:\openjdk-27
# Tue, 08 Dec 2026 23:15:40 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:15:42 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:15:42 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:46 GMT
COPY dir:32e56c0ed25fea58f5226f134f9afd598e9aed7fba472cb0cc8ef1ee07ad8887 in C:\openjdk-27 
# Tue, 08 Dec 2026 23:15:49 GMT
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
	-	`sha256:35a04c78448214482c0000d98d1953c77f431e541a47989e657bd7ceed08fcdd`  
		Last Modified: Tue, 08 Dec 2026 23:15:55 GMT  
		Size: 1.1 KB (1074 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5b694b7928e72d47963ca9791c8f2f985da23e4ba1f21a55b447922629af9f3a`  
		Last Modified: Tue, 08 Dec 2026 23:15:55 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f22e3b74552ad2323ef2f3c348aa928b457be41fabfabf98504837ecdbf08f9`  
		Last Modified: Tue, 08 Dec 2026 23:15:53 GMT  
		Size: 1.1 KB (1080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cfefbadf0a64723deea5738d16b1fc23acc528dd6951b3fcc90108e738d6c6fd`  
		Last Modified: Tue, 08 Dec 2026 23:15:53 GMT  
		Size: 77.7 KB (77675 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:18ae3a16437095e334d464309f9b126f53fa276ba6a5fc4eab3be089d7abe3ad`  
		Last Modified: Tue, 08 Dec 2026 23:15:53 GMT  
		Size: 1.1 KB (1081 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3aa71983cb5a731a1779ea8aecc3a9153f73264a8702c7f68e2d0a21872b5776`  
		Last Modified: Tue, 08 Dec 2026 23:16:00 GMT  
		Size: 59.3 MB (59329542 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e780d5df862bbc7c1a8fe1ddc8b4b22ba44576aa8a7a9f4f2238eb798b6c298c`  
		Last Modified: Tue, 08 Dec 2026 23:15:53 GMT  
		Size: 90.5 KB (90468 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
