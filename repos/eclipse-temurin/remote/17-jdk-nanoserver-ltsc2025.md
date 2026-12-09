## `eclipse-temurin:17-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:3abfaaacbd6355ccd667bbfec5958bd15067a2266f197d0c3a9d467eee6ccf7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:17-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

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
