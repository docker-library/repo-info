## `eclipse-temurin:11-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:1e3d0f104f77b476fb015aecf10a18b0945b6af7db3e31cb3630e3ce2686d124
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:11-jdk-nanoserver` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:d667f59beee2322a5d7d4956fb233d783eb9336266d7c04ebda99a00d0ecfd62
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **395.5 MB (395517416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53eaabf9dbde353efb5bfef83d39b25ca74ac18729bad15f4c38b1e6e1067c2f`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:35 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:56:36 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Tue, 08 Dec 2026 22:56:36 GMT
ENV JAVA_HOME=C:\openjdk-11
# Tue, 08 Dec 2026 22:56:37 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:56:44 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:56:45 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:57:09 GMT
COPY dir:0f344c0ddaa3ee6a52b6f0f30e9f3998555d54202a43bc9e392f1f6c87f0262e in C:\openjdk-11 
# Tue, 08 Dec 2026 22:57:15 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 22:57:15 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:699bc2de76c8942729ef247bfbe3d109a0723b9da33e5080385a831047e67cd9`  
		Last Modified: Tue, 08 Dec 2026 22:57:21 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f88848107abd052ab1e00841e0a1625b270c7e65faaeefaf99a90aa16a2b3ed0`  
		Last Modified: Tue, 08 Dec 2026 22:57:21 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ebc6a95e3bf16ce3931b94fb0bfa62da21ddaf36851fa83266f056894c55b2f8`  
		Last Modified: Tue, 08 Dec 2026 22:57:21 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8e4ce7696c787e4fd862054909be54f59f9bee07cc0881c6ff76da7af33ef9b6`  
		Last Modified: Tue, 08 Dec 2026 22:57:21 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:382dbf1d4306dc92f62fcb486ff4be362fe7588166e3ae333e521ac998b1b599`  
		Last Modified: Tue, 08 Dec 2026 22:57:20 GMT  
		Size: 71.9 KB (71948 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:79550b184fc43ba1c2a3641f4ffe28042cffc0c569e9ea556f95335d8d66f63a`  
		Last Modified: Tue, 08 Dec 2026 22:57:20 GMT  
		Size: 1.0 KB (1033 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ef64b701ba94633ee6923668d9cbab742b944bbc2c4016e9e1056bbf86273532`  
		Last Modified: Tue, 08 Dec 2026 22:57:31 GMT  
		Size: 194.9 MB (194856191 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6aecc3cfdd843af75eefa838e4768d33a8ee039aae87b21771bd3c42d91dafbb`  
		Last Modified: Tue, 08 Dec 2026 22:57:20 GMT  
		Size: 102.9 KB (102861 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e2827ce45f7beadcab61c82742e70d7c31d1b1b33fe7adc4598b792e449ce0ca`  
		Last Modified: Tue, 08 Dec 2026 22:57:20 GMT  
		Size: 1.0 KB (1036 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:11-jdk-nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:74025a2f9c9b8374881a917e031e0665150b6422afa46ce0d22099f2c5177fc2
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **321.7 MB (321703622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e625b56d019dcfefc8b4f03221eece6d3ee6a09adeadd53323938eda93615485`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:41 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:50:41 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Tue, 08 Dec 2026 22:50:42 GMT
ENV JAVA_HOME=C:\openjdk-11
# Tue, 08 Dec 2026 22:50:42 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:50:45 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:50:45 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:50:52 GMT
COPY dir:0f344c0ddaa3ee6a52b6f0f30e9f3998555d54202a43bc9e392f1f6c87f0262e in C:\openjdk-11 
# Tue, 08 Dec 2026 22:50:56 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 22:50:57 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:32ae17b027822ad556f678f08ec90921fe6fecd0d5c1326193cc5e2b45ee170e`  
		Last Modified: Tue, 08 Dec 2026 22:51:03 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:258684fa51f5ac2be0af29172de3c65351b38012985cf97ac5cb9f37f32e2883`  
		Last Modified: Tue, 08 Dec 2026 22:51:03 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:73126423ea1d77c473a6e6cb0ac4f1dfd71088821b868723256f032c20223e72`  
		Last Modified: Tue, 08 Dec 2026 22:51:03 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:47550bba9932b3893eb81a7d40616bff9179c5a56e2c55e73a60820fc76ec3d9`  
		Last Modified: Tue, 08 Dec 2026 22:51:02 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:be843d6e5f2255649cc9673ab1a4f9678a13de665e1f6497ca6c085323d46383`  
		Last Modified: Tue, 08 Dec 2026 22:51:01 GMT  
		Size: 76.8 KB (76785 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:236d14a2f907db7e7924ffa9f1b59116d5edf99babf063ed91c6eee98e0bd614`  
		Last Modified: Tue, 08 Dec 2026 22:51:01 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f4dfc40b5cbabf22bd38ed06454ef57e6fce8ed1c31ba9a6ac4c28cdcc3b0e07`  
		Last Modified: Tue, 08 Dec 2026 22:51:11 GMT  
		Size: 194.9 MB (194856702 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5cd4ddff8e37605c9bff376cd0f59a082c57cd737ac18e97cca9f591b69280f9`  
		Last Modified: Tue, 08 Dec 2026 22:51:01 GMT  
		Size: 107.4 KB (107410 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:469dff85f6c0ffef6b800ac1cf27e25b6e1764f7e244846463699ab68a818369`  
		Last Modified: Tue, 08 Dec 2026 22:51:01 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
