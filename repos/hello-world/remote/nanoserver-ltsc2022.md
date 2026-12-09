## `hello-world:nanoserver-ltsc2022`

```console
$ docker pull hello-world@sha256:14d5a2e6ae2bfc07a6f474fd227da312f09fee53df50e37a1d76b36ca32ab442
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `hello-world:nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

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
