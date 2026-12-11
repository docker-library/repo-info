## `hello-world:nanoserver-ltsc2022`

```console
$ docker pull hello-world@sha256:08230af81b2833cba22e406f07dc71381a752f495ef50f78e09ae5798e0dfa85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `hello-world:nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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
