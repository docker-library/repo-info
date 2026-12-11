## `eclipse-temurin:11-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:6b905add0c5bcd907628689662e0b24be0f53fb2d94810eb6f6c59bd1b87348e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:11-jre-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:6f7bea705f61080b30fbdfa3ae9232096794e59632b568e1877f3ce110cd2e01
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.4 MB (244421962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3614591519c4b443e8c87faebcbb543e172b25082f52aa5c1f815d8f44194a4`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:37:48 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:37:49 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 11 Dec 2026 01:37:49 GMT
ENV JAVA_HOME=C:\openjdk-11
# Fri, 11 Dec 2026 01:37:50 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:37:56 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:37:57 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:38:04 GMT
COPY dir:dc2eee05edce7996ea06c71c885c9c89788f33ff00796b939be3aae815c5118a in C:\openjdk-11 
# Fri, 11 Dec 2026 01:38:09 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3839bba064fdf5da06fbd58dd10b4f8680cca4b25c6ab430c4085a53c5a0c9e5`  
		Last Modified: Fri, 11 Dec 2026 01:38:16 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4b522ef41a9d47be56a6bc9618df9e6cec4bcdb5f14acb34607ffae8d225fe32`  
		Last Modified: Fri, 11 Dec 2026 01:38:16 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a6864e846cfebdc3cce6a43a8e7223420f756b414a3d91dbef6a8edaa2b5cdcf`  
		Last Modified: Fri, 11 Dec 2026 01:38:15 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:276536979f77ca7c4f027f8424d9e445a1d29adf83063357a54afb4a38d88232`  
		Last Modified: Fri, 11 Dec 2026 01:38:14 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:60924166ede046003951a359ee2d186b5a0c9758a7940e987a604ebe80eb7825`  
		Last Modified: Fri, 11 Dec 2026 01:38:14 GMT  
		Size: 70.4 KB (70427 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:488bf9ea49d6e3db0ba356e163fb1d1a31afe4a021ed9bf59c8c99d0fb7e9377`  
		Last Modified: Fri, 11 Dec 2026 01:38:14 GMT  
		Size: 1.1 KB (1058 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c08f82e615234b26ef28ba0edec59ab093907a0c335a245e3ab9ad0d6a4cd019`  
		Last Modified: Fri, 11 Dec 2026 01:38:19 GMT  
		Size: 43.7 MB (43748632 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dbe8ccff3fabeda95fc24d9d613f0877707d4b845240d6cfb2f6d3162e460b55`  
		Last Modified: Fri, 11 Dec 2026 01:38:14 GMT  
		Size: 103.2 KB (103191 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:11-jre-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:6939e092302d62e27c7ef25a8a8889cd421966c2faeb811c265fe41de910295c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.6 MB (170570269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b64994002c20952960ed5a5adfda680166b175f189be1fd881c13d9b799a806`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:38 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:31:38 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 11 Dec 2026 01:31:39 GMT
ENV JAVA_HOME=C:\openjdk-11
# Fri, 11 Dec 2026 01:31:39 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:31:42 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:31:42 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:31:45 GMT
COPY dir:dc2eee05edce7996ea06c71c885c9c89788f33ff00796b939be3aae815c5118a in C:\openjdk-11 
# Fri, 11 Dec 2026 01:31:48 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cdb7a762207136c7d90ce3cfbacf2106dfe78d984ba7e9af79a7c4eac9a77aa3`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0d6f5406e22d4f2205ddefc45a93dc09ea8f4a2bb2f48b1e9b981b619411bf59`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c8ff9c5e6b49daff2203755b5f6f2dce584cdee5d9bf97b5c80ff6514f572ce5`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b7b4e5fc361ba25420af84eef9748a423140a43cd721335c2c0268c800da6539`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:031eaf647638376f55d738d859d0c5da1198250edf55b1471fc5f070a5ef00f0`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 71.9 KB (71887 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1346ef9f6e4b92bfd71b8aca7df00976c70912e06bd85857eb63b5b9c4c91601`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9cd02584811a5af364c35924b62d08276fb076b42e7fbd0e77ffd35f9517a193`  
		Last Modified: Fri, 11 Dec 2026 01:31:57 GMT  
		Size: 43.7 MB (43748108 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bca844dc0aae7a88e257e42f9dcba8c146c96bfeea33aa85348893f2729f7bb8`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 89.9 KB (89886 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
