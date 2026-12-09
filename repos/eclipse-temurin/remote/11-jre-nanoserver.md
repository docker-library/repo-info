## `eclipse-temurin:11-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:52d172930cd5c122d4d67f28cf172c8ad8bca234ece86692f9dde51a2f72f2cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:11-jre-nanoserver` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:630b0fa802d9ed31c078dff7b49c2fb8d3e46c240f1ab24c8ad403988a8cb31b
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.4 MB (244408425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:148cffa0ddfb7d0bc12e87f65018a45e38a8b296ca46d3295bf191dbf41b5a3a`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:38 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:56:39 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Tue, 08 Dec 2026 22:56:40 GMT
ENV JAVA_HOME=C:\openjdk-11
# Tue, 08 Dec 2026 22:56:40 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:56:46 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:56:47 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:56:55 GMT
COPY dir:dc2eee05edce7996ea06c71c885c9c89788f33ff00796b939be3aae815c5118a in C:\openjdk-11 
# Tue, 08 Dec 2026 22:56:59 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:693d3118fd121210bb1b6f041fa122aeac494bbec05b73ad25d9f284ac0a5421`  
		Last Modified: Tue, 08 Dec 2026 22:57:05 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b31274daed94ca5ebf4b19befb2480f1e10b79458409424253ec8fd930b7e05b`  
		Last Modified: Tue, 08 Dec 2026 22:57:05 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dd4fa852f165cd0fee717695393a7ea07bd20a7d941350ab31cb4656235a38fb`  
		Last Modified: Tue, 08 Dec 2026 22:57:05 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:41cc8488a9a81ea69b43eeaa9cc2a9eef5362894c6fe60b2689b8b2f2e087e4c`  
		Last Modified: Tue, 08 Dec 2026 22:57:04 GMT  
		Size: 1.0 KB (1048 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:75616118b63cb4f81dd0c2094eb55de303493b430ebf06d5a8da435697f4ac76`  
		Last Modified: Tue, 08 Dec 2026 22:57:04 GMT  
		Size: 71.9 KB (71907 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:740a9d927fcb9072b314f1b2f31e3db0022d146963e8373515c7ac9cbcfdc323`  
		Last Modified: Tue, 08 Dec 2026 22:57:04 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:43788e5e9b384b1ee9392e57caa3db8199424424840b1a641b693541b0d09da9`  
		Last Modified: Tue, 08 Dec 2026 22:57:09 GMT  
		Size: 43.7 MB (43748224 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bea0a027c60b388d88e6fd55f4eb9a3e3bdd4dd0d1b3b72a6cf92aec8398f2f4`  
		Last Modified: Tue, 08 Dec 2026 22:57:04 GMT  
		Size: 102.8 KB (102846 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:11-jre-nanoserver` - windows version 10.0.20348.6016; amd64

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
