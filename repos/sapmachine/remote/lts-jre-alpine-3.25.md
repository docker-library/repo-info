## `sapmachine:lts-jre-alpine-3.25`

```console
$ docker pull sapmachine@sha256:894f3a1f43f121ff89566b0b22c577be31eb5a1e824d87d364d5f85f19e7882b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:lts-jre-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:5f7091387ddbf2729b09bd7a84aec0fb547d334a24bb6499a9dbeb8c1413bdaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.5 MB (64504964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f85e581e101853718645e57d837fa703dab64e3f8eae8bff2825ad553d2984c`
-	Default Command: `["sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:00:11 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-25-jre=25.0.5.1-r0 # buildkit
# Wed, 16 Dec 2026 03:00:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-sapmachine-jre
# Wed, 16 Dec 2026 03:00:11 GMT
CMD ["sh"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f325275fd82ef09001727c8a6968dd53a6bdf260ee2c949f89035e7eebf89e`  
		Last Modified: Wed, 16 Dec 2026 03:01:11 GMT  
		Size: 60.6 MB (60631147 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:b13a5c52e2e7127366f43caec13581fa45658d83fcdb553ed82296c3bacb0fb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **456.1 KB (456130 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a38aef6d84c19a404b12979aea430e97745be80bf6c2b905f7660cf98b3a38dc`

```dockerfile
```

-	Layers:
	-	`sha256:055c7712a5190d4ba8d32a8369ce524f31faa9ed0320539f4676c841c1ca7e23`  
		Last Modified: Wed, 16 Dec 2026 03:01:09 GMT  
		Size: 448.8 KB (448831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f269dc1a960b8decc5391ff53c09bbcf68bc8b8a418101013533e3e82ccd80e9`  
		Last Modified: Wed, 16 Dec 2026 03:01:09 GMT  
		Size: 7.3 KB (7299 bytes)  
		MIME: application/vnd.in-toto+json
