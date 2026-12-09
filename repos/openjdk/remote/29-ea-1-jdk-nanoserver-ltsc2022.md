## `openjdk:29-ea-1-jdk-nanoserver-ltsc2022`

```console
$ docker pull openjdk@sha256:ae92d99b12d377f7a696fadc811c413538fd4e838068005eac755e691f201de5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `openjdk:29-ea-1-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull openjdk@sha256:ab57dc93b3d10e64e69f7f8bab7e8051651c09a42d0e16044e37b9e8f190df0d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.8 MB (367778910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8fb2731abfb40a604ee584863781156e6f017586828a8ae8c9b53dd768c3b29`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:53:20 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:20:01 GMT
ENV JAVA_HOME=C:\openjdk-29
# Tue, 08 Dec 2026 23:20:01 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:20:03 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Tue, 08 Dec 2026 23:20:03 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:20:04 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 23:20:33 GMT
COPY dir:64743c5cda5966c4a6ce655625827c86a9fef344ba21e8b9576c4123c3593095 in C:\openjdk-29 
# Tue, 08 Dec 2026 23:20:39 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Tue, 08 Dec 2026 23:20:39 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9806f631d4a30451e9b2fcca45af26a18fce7e1d8fd4a9655600c5044293f33c`  
		Last Modified: Tue, 08 Dec 2026 22:54:27 GMT  
		Size: 1.1 KB (1090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f1d752ab212418373546ce2ff162212a72d07e6c0cb8afd5e4c5aaf2a938fe7`  
		Last Modified: Tue, 08 Dec 2026 23:20:45 GMT  
		Size: 1.1 KB (1078 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:55e53769d9366a2a8a643bd338914bb0693b8199f014dfcc9c2d748d1775e1af`  
		Last Modified: Tue, 08 Dec 2026 23:20:45 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f4d2e71bf5546a1878b015531b3db6ec390c789ba42eb24cf31a216df5a9d79f`  
		Last Modified: Tue, 08 Dec 2026 23:20:45 GMT  
		Size: 77.2 KB (77224 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e38745d1f1bfb5a76324af7efd15172d68d4d25e7b90f62e15717fa5dec1515`  
		Last Modified: Tue, 08 Dec 2026 23:20:43 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7f679f55fcff7a3e781404b00f8da61f55c6d11537c7c980e77e41b1468d01f2`  
		Last Modified: Tue, 08 Dec 2026 23:20:43 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5111c55ac37cef9cd8e2012ea67c30b0f92775a41682239d4e63ecc92603636c`  
		Last Modified: Tue, 08 Dec 2026 23:20:58 GMT  
		Size: 240.9 MB (240930734 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9c5e4d033f1f9550d7da19f293f522e213febb244f8a3dc08341558b87124cb6`  
		Last Modified: Tue, 08 Dec 2026 23:20:43 GMT  
		Size: 108.2 KB (108230 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ac4ca4c98abd6825428cc3dbd8b33538ea1ebc43e202af293fd400b27bdeae26`  
		Last Modified: Tue, 08 Dec 2026 23:20:43 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
