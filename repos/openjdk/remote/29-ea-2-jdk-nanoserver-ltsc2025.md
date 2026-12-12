## `openjdk:29-ea-2-jdk-nanoserver-ltsc2025`

```console
$ docker pull openjdk@sha256:aa6805eaac5a36075b9fb0f66ee8f2f104637ae063d44ba633e86289300f0ce3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `openjdk:29-ea-2-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:885c8ca6a753714e97b9ea5edd7dc3f1253c8d8dcb8256974893c3d9fef572a1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.6 MB (441558080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4c0c22d0b9ca8c40c92d5d1d3c568c63ebe904a77d716aed5aa377e19f0b76f`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Sat, 12 Dec 2026 00:15:49 GMT
SHELL [cmd /s /c]
# Sat, 12 Dec 2026 00:15:50 GMT
ENV JAVA_HOME=C:\openjdk-29
# Sat, 12 Dec 2026 00:15:50 GMT
USER ContainerAdministrator
# Sat, 12 Dec 2026 00:15:59 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Sat, 12 Dec 2026 00:16:00 GMT
USER ContainerUser
# Sat, 12 Dec 2026 00:16:00 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:17:14 GMT
COPY dir:99096fbfe07a6702153b5ed9bc1acbe09e12aca7e7ef33c18004b0c584726ce1 in C:\openjdk-29 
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
	-	`sha256:0c6ef0665fdc12e0d1a0b41f7773c25378f965c30e19a6c2cf06d5784a0cfb12`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0c965e1e213c26413cd08868bfb989894b927c0c38ef9fda399b4026bbadb6a6`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 1.1 KB (1087 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e262b5092d38b33929cf958f37bba25ae28b2b4f790c7d7adfc2f310e03da1c5`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:63d1ae35fb58f1be7e67069252d9886aac44f5dbcec88df3986b1e59f925dcb1`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 70.1 KB (70122 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fd2fbfc28d0dc84f357a0c13d214b011047d6a6a35c5c7ae6a3bb50bd2e9c7cd`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5c7619a22ff5aad3ff4bc6c519f1bfa172bdf3cd846009cb183777e2a12c9611`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4743dd42cf8f26048bf950618aeb65e2804746f835a55eb5c1afb4feab583c99`  
		Last Modified: Sat, 12 Dec 2026 00:17:44 GMT  
		Size: 240.9 MB (240884636 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a6be40b733070cc8ee2a112791c08056194dbe9c65e29ea296f739b346a3da1d`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 102.6 KB (102562 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:54ca4f0c2067bd85405ad14eba13ef6f837f75472ddcf9e72f61aca4339471c8`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
