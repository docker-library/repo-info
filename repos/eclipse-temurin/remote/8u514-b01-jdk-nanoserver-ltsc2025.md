## `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:d662b806a580be357beaf5b1f60600e4788328db3e9e1a41ce06e87e9eae0d57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull eclipse-temurin@sha256:bbdc920ee0d06d7d0c7c86b057925fc2657db40722ba6d4ebbc62da25bc072be
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.4 MB (302398274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d48514d2e60c112038c1ae6ff63728e84e1033b7677ae0019601bccc11e83218`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 11 Nov 2026 22:43:48 GMT
RUN Apply image 10.0.26100.33828
# Mon, 30 Nov 2026 20:11:33 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:11:33 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 20:11:33 GMT
ENV JAVA_HOME=C:\openjdk-8
# Mon, 30 Nov 2026 20:11:34 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:11:46 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:11:46 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:12 GMT
COPY dir:6d3980a5bf70eb71b97d122da163340862030eeaf63240d1bc6d3d4a116d5319 in C:\openjdk-8 
# Mon, 30 Nov 2026 20:12:18 GMT
RUN echo Verifying install ...     && echo javac -version && javac -version     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:6ba6a8d6630dc641648821a651879fd111e21b736d72f09f1eabafe7a0e18a9a`  
		Last Modified: Fri, 13 Nov 2026 21:31:52 GMT  
		Size: 200.2 MB (200239817 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4276df817cdd53629706335ebcccea5979e6207948671fbb8933d1ac564621f2`  
		Last Modified: Mon, 30 Nov 2026 20:12:24 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dbc1dec1b3b09f0947fc69efc78ccf953fea45618925daf45eca5a3fe925c4b4`  
		Last Modified: Mon, 30 Nov 2026 20:12:24 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fb963f5a3e300423e0cc4a5c6ee75790d5a79f1ae6c98a52acb39963297c759e`  
		Last Modified: Mon, 30 Nov 2026 20:12:23 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:88b42e7c3973084b09ac341bc9d0d9419b53f5137a3bc270a7c4c890edb746d8`  
		Last Modified: Mon, 30 Nov 2026 20:12:22 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ba7b62919e382c532f8136c70b6b336d01c5b022f94e75e3d66326ba46a943aa`  
		Last Modified: Mon, 30 Nov 2026 20:12:22 GMT  
		Size: 70.4 KB (70399 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f5f503b13d21807cc2a7f2cec91892350fa4385cb49993c0f127f27bd31365d`  
		Last Modified: Mon, 30 Nov 2026 20:12:22 GMT  
		Size: 1.0 KB (1006 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d7f051679b808dc0117fcf72a9bbf728be6b211bfd51d71e657864dff9292b56`  
		Last Modified: Mon, 30 Nov 2026 20:12:28 GMT  
		Size: 102.0 MB (101980591 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:71e69af2f4cb40535acc9c0fdfbb38cfb8b1947c7f3ec7b21b7cee8c80f375c5`  
		Last Modified: Mon, 30 Nov 2026 20:12:22 GMT  
		Size: 102.4 KB (102387 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
