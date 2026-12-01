## `openjdk:28-ea-26-jdk-nanoserver-ltsc2022`

```console
$ docker pull openjdk@sha256:45b8d5aa5a5a926cf8563ae39d9e9472fcf55f423f6c3ee2cf8ba453b613b715
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `openjdk:28-ea-26-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull openjdk@sha256:55312c2b5a1fdc2dff3e6624484f5d76e2f9394a766d769d65f1afdfc130886a
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.3 MB (367289663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c824344a178ebe1fe74396d368b5d545ca8af411de7d012ac1c73320d31b4802`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Thu, 12 Nov 2026 02:20:28 GMT
RUN Apply image 10.0.20348.5873
# Mon, 30 Nov 2026 22:07:32 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 22:07:33 GMT
ENV JAVA_HOME=C:\openjdk-28
# Mon, 30 Nov 2026 22:07:33 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 22:07:44 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Mon, 30 Nov 2026 22:07:45 GMT
USER ContainerUser
# Mon, 30 Nov 2026 22:07:45 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 22:09:20 GMT
COPY dir:7f2e2758c85324179c89f9ba5021c2af9b4f4037b18914c8803a5ab83b41dd33 in C:\openjdk-28 
# Mon, 30 Nov 2026 22:09:26 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Mon, 30 Nov 2026 22:09:26 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:533f90db12914056d2c2d338afdeb6ce815e38f2a5fdf28be8b9614e39964ffc`  
		Last Modified: Fri, 13 Nov 2026 18:24:32 GMT  
		Size: 126.3 MB (126273899 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fcaa5d127e536526e3f5cb4d088354f834a0612a7d7a8af6bebc9677c9cbf6d3`  
		Last Modified: Mon, 30 Nov 2026 22:09:32 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:89c20cc0721749469700bccc27d1633745cba9c4592edcb29b366bbac0be01fe`  
		Last Modified: Mon, 30 Nov 2026 22:09:32 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:af3e73dca77d504e79c7bd539019327bf3def7174af84cf0ea98d005b12200f7`  
		Last Modified: Mon, 30 Nov 2026 22:09:32 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dc1b3d306e16fdfd3aef0e119aa5f32e12375b75fa23e51d79f96f4f1a82fb1c`  
		Last Modified: Mon, 30 Nov 2026 22:09:32 GMT  
		Size: 85.9 KB (85873 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d3d6f1ca97b430b63e2c8a572bf327767d2c5475e3a704dca2e5d4dd55abf2dc`  
		Last Modified: Mon, 30 Nov 2026 22:09:30 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ccc559f90745d29cf25347687c5fd8a6e88e9b2912b0c9f5a060e61d3e3933e3`  
		Last Modified: Mon, 30 Nov 2026 22:09:30 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:230f00ebff6a49219227365477eaa390c22fb8a57f886ad6ef916234a25ebb25`  
		Last Modified: Mon, 30 Nov 2026 22:09:47 GMT  
		Size: 240.8 MB (240830425 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a36c6589ff589473bfa222612325c91d3bb0e5bf22728f361209ea1dfffb59d8`  
		Last Modified: Mon, 30 Nov 2026 22:09:30 GMT  
		Size: 93.1 KB (93132 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:87ca7761b8522098ecc9c6b84adfbb06f0050a69093e47cb05c53d0f9f5b1a62`  
		Last Modified: Mon, 30 Nov 2026 22:09:30 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
