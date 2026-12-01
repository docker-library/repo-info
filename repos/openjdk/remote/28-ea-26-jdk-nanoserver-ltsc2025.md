## `openjdk:28-ea-26-jdk-nanoserver-ltsc2025`

```console
$ docker pull openjdk@sha256:dbfbd67ef158311cb77e66cfaeac6576ca4044f22a2b7e41ac740e737be5782b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `openjdk:28-ea-26-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull openjdk@sha256:5b2854ef18b1dd9c11a16205317ba14df2dd4db5d762076378d36043b24ade5b
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.3 MB (441258988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1040df65cf263279c6e6dc18c4a97af2ed893d6cbd93fa73c6b7c475ccdaa5f`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 11 Nov 2026 22:43:48 GMT
RUN Apply image 10.0.26100.33828
# Mon, 30 Nov 2026 22:07:28 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 22:07:29 GMT
ENV JAVA_HOME=C:\openjdk-28
# Mon, 30 Nov 2026 22:07:29 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 22:07:35 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Mon, 30 Nov 2026 22:07:35 GMT
USER ContainerUser
# Mon, 30 Nov 2026 22:07:36 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 22:08:11 GMT
COPY dir:7f2e2758c85324179c89f9ba5021c2af9b4f4037b18914c8803a5ab83b41dd33 in C:\openjdk-28 
# Mon, 30 Nov 2026 22:08:18 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Mon, 30 Nov 2026 22:08:18 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6ba6a8d6630dc641648821a651879fd111e21b736d72f09f1eabafe7a0e18a9a`  
		Last Modified: Fri, 13 Nov 2026 21:31:52 GMT  
		Size: 200.2 MB (200239817 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5e8138e909cdf1cf62ca23b81ad8133288ad4292d21323c9712bb7685c91cc9e`  
		Last Modified: Mon, 30 Nov 2026 22:08:24 GMT  
		Size: 1.0 KB (1031 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:23b0eeb3b2c5d9a6415336dcb5b7cbafdfc40f280e3a7a803b511a9b0c5bd4ac`  
		Last Modified: Mon, 30 Nov 2026 22:08:24 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:438d8e8b4db9e67070895f93bc1d810bddb677aae6ef615714b68d880bb58c50`  
		Last Modified: Mon, 30 Nov 2026 22:08:24 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9edc4e9b6df413952e4c52389d5a17fe9dafa2363c6964f2fbdb45caff3aba88`  
		Last Modified: Mon, 30 Nov 2026 22:08:24 GMT  
		Size: 70.0 KB (70013 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b598a66fac3ee6f980e79fb1711ec29283e5770fd5b8069a5590bd65e7b4dee1`  
		Last Modified: Mon, 30 Nov 2026 22:08:22 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:753131f772172c0561c4f94892a7e215f0b77e25458ec3ed2a9ce77002a9b751`  
		Last Modified: Mon, 30 Nov 2026 22:08:22 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1563a64cff123d6581ffc70f285d9da8202e7d4a35bb73e25308dec227dff2ad`  
		Last Modified: Mon, 30 Nov 2026 22:08:39 GMT  
		Size: 240.8 MB (240830721 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:674618b4190b1247cb263c871afc1cb30a194bc605bebb7f0be28c2625803100`  
		Last Modified: Mon, 30 Nov 2026 22:08:22 GMT  
		Size: 112.2 KB (112230 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f60a93f85a01255fe8ecd891200a548206bb34f7e120e0394e85c273c1e8f7e3`  
		Last Modified: Mon, 30 Nov 2026 22:08:22 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
