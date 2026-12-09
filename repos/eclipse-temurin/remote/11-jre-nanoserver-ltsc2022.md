## `eclipse-temurin:11-jre-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:8a0d846e84094b0a7b441183e79a074d03ffe43ace242dfdb15a3b4be09eedff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:11-jre-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:022d7aa25b82f02f63a94a3ce23322e4d89186a1d86d2506d0e5709b9563e48d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.6 MB (170569505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ab4efd64f58a3412108ab4ff7c4f9ccdc9831ce5cabc499dd4a799f45b037c3`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:38 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:50:39 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Tue, 08 Dec 2026 22:50:39 GMT
ENV JAVA_HOME=C:\openjdk-11
# Tue, 08 Dec 2026 22:50:40 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:50:42 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:50:42 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:50:51 GMT
COPY dir:dc2eee05edce7996ea06c71c885c9c89788f33ff00796b939be3aae815c5118a in C:\openjdk-11 
# Tue, 08 Dec 2026 22:50:54 GMT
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
	-	`sha256:5a8066629f0b964b74e5bacd7a860ccad12c17a3603f32bcd103858b10d9f21b`  
		Last Modified: Tue, 08 Dec 2026 22:50:59 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:436eeab15280cbd3fd208641913a4bd909d071ee4874e095e408df43138ff579`  
		Last Modified: Tue, 08 Dec 2026 22:50:59 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:693af55a8e36c7947e35e1adad008904a7d7e7ec06a9c9c16c2e0061a006924d`  
		Last Modified: Tue, 08 Dec 2026 22:50:58 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:26cd01de948e6f40337fff31c0278f661f912be1833297e76b1164db970a2d35`  
		Last Modified: Tue, 08 Dec 2026 22:50:58 GMT  
		Size: 71.6 KB (71556 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:33c207e56bfc606b6534bfd509913c5a0d112d8965021bbdfd984ffa840b3719`  
		Last Modified: Tue, 08 Dec 2026 22:50:58 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:98b264463f71333c416e45595fdecdc19f5c83622f102769f902b91882ffefff`  
		Last Modified: Tue, 08 Dec 2026 22:51:03 GMT  
		Size: 43.7 MB (43747325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:77189ffb2e6877221cc9c759c4b6b2a4bc43d23281c248fa3b8eb0a80fbd734d`  
		Last Modified: Tue, 08 Dec 2026 22:50:58 GMT  
		Size: 88.9 KB (88892 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
