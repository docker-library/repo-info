## `sapmachine:lts-jdk-alpine-3.25`

```console
$ docker pull sapmachine@sha256:c7c912f772cb6faf7e1c784523283bdc7575884ec131591d87be716e9f842ee6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:lts-jdk-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:2e6e3abd3dfa66b35c65ff6fca0cff0fb6f19bd2ccd12b25a225b69fa10e263a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.4 MB (142383467 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e5e22da53f330c6d1a3a2d9080a465b7c6d5900ced23163da3d3346a2d6cb86`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:00:28 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-25-jdk=25.0.5.1-r0 # buildkit
# Wed, 16 Dec 2026 03:00:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-sapmachine-jdk
# Wed, 16 Dec 2026 03:00:28 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b90c9cbdd81973810f86fb6f288b3a957fbc38b7da1f06ab5126d40fd56af5f0`  
		Last Modified: Wed, 16 Dec 2026 03:01:17 GMT  
		Size: 138.5 MB (138509650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:a37b2e5329be376c1df2ae274d55369e8d4664f96b5c1a89e473ee39d4145c5c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **481.7 KB (481692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3027774469659865887eb17dc91e33e713ebd69ee9c58044be20cb7b1d8c4fea`

```dockerfile
```

-	Layers:
	-	`sha256:007767c6791137962b947e12f2b9b728e3063282a633675a8b8f5bce37469281`  
		Last Modified: Wed, 16 Dec 2026 03:01:14 GMT  
		Size: 473.4 KB (473408 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f02423c1af40fa19e874f3162d04fe2d257ecd94c0df75c7871c5b877813118b`  
		Last Modified: Wed, 16 Dec 2026 03:01:14 GMT  
		Size: 8.3 KB (8284 bytes)  
		MIME: application/vnd.in-toto+json
