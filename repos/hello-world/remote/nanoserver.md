## `hello-world:nanoserver`

```console
$ docker pull hello-world@sha256:895135fc99650c39593992cf35d2d1c34759015a372c48341f0b9d35bd7f2ca8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `hello-world:nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull hello-world@sha256:8225ae91a11fca616c62c2b72ca387067a9b889334188dacb95dba13e6545d94
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.5 MB (200497320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc66c2d4f66f0bd1c94989532680d00a14fc1559cbca5ff002d5fc51dd185887`
-	Default Command: `["cmd","\/C","type C:\\hello.txt"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 00:32:27 GMT
RUN cmd /S /C #(nop) COPY file:22c7ae19fd4cf03d26e9cf1357869206bf69101c4233df05ad5f8fa29b73cde4 in C: 
# Fri, 11 Dec 2026 00:32:30 GMT
RUN cmd /S /C #(nop)  CMD ["cmd" "/C" "type C:\\hello.txt"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f62ab55c052f94b758f1343ca3e518eaceece6d93e3e1cd8c2c4574d1d86bda`  
		Last Modified: Fri, 11 Dec 2026 00:32:34 GMT  
		Size: 1.8 KB (1782 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cb3783a6aa033c12f05d37b80cadb27b281a0d115e2531ec14b390a51b2bb157`  
		Last Modified: Fri, 11 Dec 2026 00:32:34 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `hello-world:nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull hello-world@sha256:639df4e16baa80439e459bf2eba6458c12cae73f37afb76baa0b98f16e5862a0
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.7 MB (126657921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44437c5560ee61c0eb36f70750aedb3e6afa7504e24197c873324c139022fad9`
-	Default Command: `["cmd","\/C","type C:\\hello.txt"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 00:32:45 GMT
RUN cmd /S /C #(nop) COPY file:9fca1d3c77d0758894ceeb7952e49e3b465b238dc4943832e9436b0ce84d8ae0 in C: 
# Fri, 11 Dec 2026 00:32:46 GMT
RUN cmd /S /C #(nop)  CMD ["cmd" "/C" "type C:\\hello.txt"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:03f87c27c33a3a6b23adf74832a62d53cc54b68c7fb57cc21ea9bbbd0cfe93ab`  
		Last Modified: Fri, 11 Dec 2026 00:32:51 GMT  
		Size: 1.8 KB (1799 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4bdc7b9398c7452124af87cab7aaecd3c067b61112599757c13476a8a31d9215`  
		Last Modified: Fri, 11 Dec 2026 00:32:51 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
