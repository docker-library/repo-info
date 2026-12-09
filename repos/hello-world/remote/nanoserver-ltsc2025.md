## `hello-world:nanoserver-ltsc2025`

```console
$ docker pull hello-world@sha256:87412c37f36bbb5757c60efdfe03d56092eff28e7f0d1e0a00e3918069df9557
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `hello-world:nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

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
