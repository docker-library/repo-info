## `eclipse-temurin:17-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:42dfbbfdd8f624e93f6ad16332a31c51239ffd770c543f1c9ef3b87e4ad86e6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:17-jdk-nanoserver` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:a29a71f81dda16e8e947f1f87da7c7bbed98f2ebb815e55bd18a732ba7ca306d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **388.6 MB (388648997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a47c6f15e839378cbd511c49de80edf68e50dedfc802cb4efe9018fee7ae15e5`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:32 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:56:33 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Tue, 08 Dec 2026 22:56:33 GMT
ENV JAVA_HOME=C:\openjdk-17
# Tue, 08 Dec 2026 22:56:34 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:56:39 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:56:39 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:56:59 GMT
COPY dir:ce4f5a82791b09892736751511ac6b2ba1bbd40df1da7006682a8c44df702997 in C:\openjdk-17 
# Tue, 08 Dec 2026 22:57:05 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 22:57:06 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5891efebbc78bb63297b91cc5e5adc3fecc945683561bf73aba1f1bdc193329`  
		Last Modified: Tue, 08 Dec 2026 22:57:12 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eda606fb680e586a9072fd1af79238fb81f6befe637e0128a321c192add042ab`  
		Last Modified: Tue, 08 Dec 2026 22:57:11 GMT  
		Size: 1.0 KB (1033 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b656e4e893c9a0ce4222e92401ae18d8cbecf80580ca8d31e4726dea2f301881`  
		Last Modified: Tue, 08 Dec 2026 22:57:12 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3f0890fde7a1d019c149552b7bca777a9a41bf1b6be23982c46495cde77b4c63`  
		Last Modified: Tue, 08 Dec 2026 22:57:11 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5bcde6d85f0abe8f4ea57ee2bd5b0fc159b2df239e8c8e8a2c244c492ffa4985`  
		Last Modified: Tue, 08 Dec 2026 22:57:10 GMT  
		Size: 72.2 KB (72182 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a935ec663263952f537598c397f523d33a98f9cce67285208e0538651a5149fe`  
		Last Modified: Tue, 08 Dec 2026 22:57:10 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:91aeca9bbd6369f32c04e3e579c090637d9830661612cc7c96076d1cbbb3926c`  
		Last Modified: Tue, 08 Dec 2026 22:57:21 GMT  
		Size: 188.0 MB (187977968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:91faf8eb4f8455691b2a4378eb2db06056e5d9db773892abe0fa7cad65e8c4d6`  
		Last Modified: Tue, 08 Dec 2026 22:57:10 GMT  
		Size: 112.4 KB (112377 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f4327b550078f8f379f653fbffe78599848db7ab94b00a1f97654e4d9a957e4f`  
		Last Modified: Tue, 08 Dec 2026 22:57:10 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:17-jdk-nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:0a42734999f7fb4973ce7f0f4c4ac43133cc20af4ae6b626ffdb2b8b755095fd
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **314.8 MB (314823595 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc4d54ae801133320649805a8986f010b5c1cd957921e3e2ef20b0207565243a`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:41 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:45 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Tue, 08 Dec 2026 23:14:45 GMT
ENV JAVA_HOME=C:\openjdk-17
# Tue, 08 Dec 2026 23:14:45 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:47 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:47 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:14:54 GMT
COPY dir:ce4f5a82791b09892736751511ac6b2ba1bbd40df1da7006682a8c44df702997 in C:\openjdk-17 
# Tue, 08 Dec 2026 23:14:58 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 23:14:59 GMT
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
	-	`sha256:ab6366f317dcb5ae5562dd877a1cb1d3f77adcb0d7bbc104c0404dbfb4a1b97e`  
		Last Modified: Tue, 08 Dec 2026 23:15:05 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0cb01e8d04280e50146ad8e4841613ca20147c48f3b17d79894e5c83e6aaf52a`  
		Last Modified: Tue, 08 Dec 2026 23:15:05 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a14e5fba8f5f6fc5ed0f72e363540d2decacc657cbbd88dab54029e505eae34a`  
		Last Modified: Tue, 08 Dec 2026 23:15:04 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:25b3d60e39ee1e3d5a033ec67fd2b8c22d4614546467636370d8c76e41e19764`  
		Last Modified: Tue, 08 Dec 2026 23:15:03 GMT  
		Size: 76.4 KB (76351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9c083cda8691e6c5e7b38d676ae74449c039674653d96e2a6080f9c9ec5c90be`  
		Last Modified: Tue, 08 Dec 2026 23:15:03 GMT  
		Size: 1.1 KB (1078 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0fc4c08e105cb708dae03051c109911ed910156a7b2e1ff2980d666fc8359fd0`  
		Last Modified: Tue, 08 Dec 2026 23:15:13 GMT  
		Size: 188.0 MB (187977993 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b148ad522eb62def4fdef3e34d9699d770fd0b75b770350de18354b9059a4e58`  
		Last Modified: Tue, 08 Dec 2026 23:15:03 GMT  
		Size: 106.5 KB (106525 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b263316347efecdda2a34a4c2443748525fa19d0b21faa5ef45085ed784f7e9b`  
		Last Modified: Tue, 08 Dec 2026 23:15:03 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
