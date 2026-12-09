## `eclipse-temurin:11-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:941d6d9274d198c28e4b427d78c49bcf506551866536597d8b6f033cc5747902
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:11-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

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
