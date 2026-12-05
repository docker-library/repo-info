## `openjdk:28-ea-27-jdk-nanoserver-ltsc2025`

```console
$ docker pull openjdk@sha256:0affc7dd5766c23ddfb11889c57932fe516031ecb00ebd7493424d9aaeeda030
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `openjdk:28-ea-27-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull openjdk@sha256:7104962f607ffbb35d19f81781189b7a7dc50374410a3be9a4fdf145c239d375
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.3 MB (441266610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae8d79cbcee2793860dafb1ca5eee70a4f4664d1c13e0834b70166f8402aeb3d`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 11 Nov 2026 22:43:48 GMT
RUN Apply image 10.0.26100.33828
# Fri, 04 Dec 2026 23:21:07 GMT
SHELL [cmd /s /c]
# Fri, 04 Dec 2026 23:21:09 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 04 Dec 2026 23:21:10 GMT
USER ContainerAdministrator
# Fri, 04 Dec 2026 23:21:28 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Fri, 04 Dec 2026 23:21:29 GMT
USER ContainerUser
# Fri, 04 Dec 2026 23:21:30 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 23:22:51 GMT
COPY dir:d008ef3c2d059c9a5ef63cc6c1c2307ce476eb5a80dc1e29cb2a2f2b13ada626 in C:\openjdk-28 
# Fri, 04 Dec 2026 23:22:59 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Fri, 04 Dec 2026 23:22:59 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6ba6a8d6630dc641648821a651879fd111e21b736d72f09f1eabafe7a0e18a9a`  
		Last Modified: Fri, 13 Nov 2026 21:31:52 GMT  
		Size: 200.2 MB (200239817 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5694663648b5ab2f69cd20e17e97aa8c7c5385b393e56ce7d9cf0658e632efe`  
		Last Modified: Fri, 04 Dec 2026 23:23:12 GMT  
		Size: 1.1 KB (1100 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ae276563deb872b205536be05da96aa08e456976d3a640053a5f80d73580171f`  
		Last Modified: Fri, 04 Dec 2026 23:23:12 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7a7a631ed1c177a781168ae67d093a7592606cc316ebe368a04016285fab346a`  
		Last Modified: Fri, 04 Dec 2026 23:23:12 GMT  
		Size: 1.1 KB (1050 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7bf7adcdefe2c2bfc7b1f481aaf6addc37ace528e8633d4c83f9e0200d43dd38`  
		Last Modified: Fri, 04 Dec 2026 23:23:12 GMT  
		Size: 70.1 KB (70051 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6b6e61385440ef6436a2774e5f011be9fab5783ebf29c78155559c03c50b11ea`  
		Last Modified: Fri, 04 Dec 2026 23:23:10 GMT  
		Size: 1.1 KB (1080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6229d69a6e57a56b6339d81ba860807882836c36c018b4b66faca3fc06437a5f`  
		Last Modified: Fri, 04 Dec 2026 23:23:10 GMT  
		Size: 1.0 KB (1036 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c0867ffe05f17c6423eec5af3f3b46819341bf026b791cce142d7de79d0d9d4d`  
		Last Modified: Fri, 04 Dec 2026 23:23:26 GMT  
		Size: 240.9 MB (240856821 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:70c7068bf4cc49cc3af6bf37da97b7e20c4f9c6ec282d9785543adfd77e0c65f`  
		Last Modified: Fri, 04 Dec 2026 23:23:10 GMT  
		Size: 93.6 KB (93569 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:04693c717a75a64fa3a6fda0a643b1614669d0d9d563d00ef58da977d40be334`  
		Last Modified: Fri, 04 Dec 2026 23:23:10 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
