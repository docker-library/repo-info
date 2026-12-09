## `sapmachine:lts-jre-alpine-3.25`

```console
$ docker pull sapmachine@sha256:1caf9802d51928d89f696c6c13367f580b569f4a87045edf3dffd5cece4509c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:lts-jre-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:d106dfe707784ea2c22a73100ba74fa43f6ac5675ca3e256f92314c1027f21b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.5 MB (64501217 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de744c48e6709fdd70585f88cf537c8247f64a4675e959c6f802e76cac472627`
-	Default Command: `["sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:24:02 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-25-jre=25.0.5.1-r0 # buildkit
# Tue, 08 Dec 2026 22:24:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-sapmachine-jre
# Tue, 08 Dec 2026 22:24:02 GMT
CMD ["sh"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5e87ea2ac62bc8a381a7914090a1188c98217c4b2767ed7477b8ac22e8ef92c`  
		Last Modified: Tue, 08 Dec 2026 22:24:15 GMT  
		Size: 60.6 MB (60631133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f42f80ef7a5ebc32094a61716f2fdc61eb971e5fb1598e3c2141fcadad330266
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **440.2 KB (440191 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eac8e30dc8093dfdcaba75ec4340e1e8e01f3724203cef787e3c0b96b1708c4e`

```dockerfile
```

-	Layers:
	-	`sha256:5cc8c7098805407df6fc2d6951b5aa13d5d980c1ea6e97813d15f6bc2a474a62`  
		Last Modified: Tue, 08 Dec 2026 22:24:13 GMT  
		Size: 432.9 KB (432892 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a072fcaa8791b6172e92e5a8da3486c33dcd738e7fa072c9f6d8ef0c2224353`  
		Last Modified: Tue, 08 Dec 2026 22:24:13 GMT  
		Size: 7.3 KB (7299 bytes)  
		MIME: application/vnd.in-toto+json
