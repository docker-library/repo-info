## `hello-world:nanoserver`

```console
$ docker pull hello-world@sha256:8f3e8a8a45ca395c8aa8838b15f76a0f2175c9eb49dc0730379810caf12c2959
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `hello-world:nanoserver` - windows version 10.0.26100.34029; amd64

```console
$ docker pull hello-world@sha256:15d4a8ebe0b030049143689007a9bfde2295b9c41a107b395db92bb7b6d75a53
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.5 MB (200483020 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5473188c6e4138d5fee3ed35f296d208b42923cfa61023d35fac68eb6d63fd17`
-	Default Command: `["cmd","\/C","type C:\\hello.txt"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:07:53 GMT
RUN cmd /S /C #(nop) COPY file:22c7ae19fd4cf03d26e9cf1357869206bf69101c4233df05ad5f8fa29b73cde4 in C: 
# Tue, 08 Dec 2026 22:07:54 GMT
RUN cmd /S /C #(nop)  CMD ["cmd" "/C" "type C:\\hello.txt"]
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d08790e53cd1a5508375877b97dae3ed7fafa218747ed27e3610c78394d3e7c9`  
		Last Modified: Tue, 08 Dec 2026 22:07:58 GMT  
		Size: 1.8 KB (1750 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6b6655835f89d1da4f4b90fa90ee7f22c975ed51ecc76f6f15edd4f4a4c479c3`  
		Last Modified: Tue, 08 Dec 2026 22:07:58 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `hello-world:nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull hello-world@sha256:dffd9ea67e74128e644c1202b08711cdb417542b93e3b5bf9cf93957187f1bad
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.7 MB (126659182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f44dbe408441f2a2c6ef40400d64d71ca889b629ef2621c82c2249099f3fd879`
-	Default Command: `["cmd","\/C","type C:\\hello.txt"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:06:14 GMT
RUN cmd /S /C #(nop) COPY file:9fca1d3c77d0758894ceeb7952e49e3b465b238dc4943832e9436b0ce84d8ae0 in C: 
# Tue, 08 Dec 2026 22:06:16 GMT
RUN cmd /S /C #(nop)  CMD ["cmd" "/C" "type C:\\hello.txt"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:579a9e2e5a3603d6e4ca485f8093c815f60694acac399758e621dd26e5b24e38`  
		Last Modified: Tue, 08 Dec 2026 22:06:20 GMT  
		Size: 1.8 KB (1791 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:504de6a851cc0509698f3f3d919c72e4892d62283a64bb77a7dcbc69ac553e11`  
		Last Modified: Tue, 08 Dec 2026 22:06:20 GMT  
		Size: 1.0 KB (1028 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
