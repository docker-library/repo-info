## `openjdk:28-ea-27-jdk-nanoserver-ltsc2025`

```console
$ docker pull openjdk@sha256:58928af7dae1a5802ef0313091ee7a998acf9b97e9326d11949085e9daa9a5d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `openjdk:28-ea-27-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull openjdk@sha256:ff6587a07a718423aae53f4c284199260af1ca42a9efe4b65883b6e89e24ce06
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.5 MB (441527285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f01cfbec31330266c0d4cb5b65269028a0cb5f32e3bec6c2cdf2fde610486e3f`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:54 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:15:42 GMT
ENV JAVA_HOME=C:\openjdk-28
# Tue, 08 Dec 2026 23:15:43 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:15:44 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Tue, 08 Dec 2026 23:15:44 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:45 GMT
ENV JAVA_VERSION=28-ea+27
# Tue, 08 Dec 2026 23:16:09 GMT
COPY dir:d008ef3c2d059c9a5ef63cc6c1c2307ce476eb5a80dc1e29cb2a2f2b13ada626 in C:\openjdk-28 
# Tue, 08 Dec 2026 23:16:14 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Tue, 08 Dec 2026 23:16:15 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:312dc6bd86d36bf198b96a12d9458b7a1a39dfe14aa3b2155b9554d4c26b5865`  
		Last Modified: Tue, 08 Dec 2026 22:57:30 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:efd2dd110ead991d2e91c1c05a6d2b13064c5a0b9c0f0d8bc0e2df27d8ee11c4`  
		Last Modified: Tue, 08 Dec 2026 23:16:22 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dbdc22f71204394f09ddf091848bd263ece9a3a535d0613ae45a8f9c4c49b180`  
		Last Modified: Tue, 08 Dec 2026 23:16:22 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ae9340f751b3c3da2d99a5c0c8fab5ed2b6896498e23af3be5caaac56c228089`  
		Last Modified: Tue, 08 Dec 2026 23:16:22 GMT  
		Size: 72.0 KB (72011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5ff734959d15263e5043efb85637a03ffd0c387b14a6b7769507ebc62b336c7`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9214de85fa251197c35f73b4ac3780dbb146a203fee5022fc653c71018e947ee`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 1.0 KB (1033 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b542874737fd44271a938449a07837b00fc9a67c1ba9c4e27ebf04e65d6752f`  
		Last Modified: Tue, 08 Dec 2026 23:16:36 GMT  
		Size: 240.9 MB (240856133 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0973b96631574bfdd4bbac23996a0523a51d96c9c2c14f6b630cf30928605ade`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 112.8 KB (112782 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1ecca71bfdf28799256cb462e8da97f04f931410b152bf179e808623050c08fc`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
