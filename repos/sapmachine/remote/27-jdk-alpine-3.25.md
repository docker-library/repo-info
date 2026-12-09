## `sapmachine:27-jdk-alpine-3.25`

```console
$ docker pull sapmachine@sha256:4d6879d819418c330b48c123b8c96bc9486b7d0b26e7f00a9012446e897efb17
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:27-jdk-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:dc7443bfbd18094e54554a2962f8ed0ec3285a40dbef9caa53b5f8495181d387
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.6 MB (143569832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2ca151d21d0eee284748a0a47a6d16918cc4673ead8b3bd814ffb11d6472538`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:23:11 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-27-jdk=27.0.1.1-r0 # buildkit
# Tue, 08 Dec 2026 22:23:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-sapmachine-jdk
# Tue, 08 Dec 2026 22:23:11 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2ea81cd4c90c652e334942609d3ce8de8484525d21e06132ad8f9333ea56681`  
		Last Modified: Tue, 08 Dec 2026 22:23:27 GMT  
		Size: 139.7 MB (139699748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:69dbae7d77e0e6469331824a3ed7460a65b7ebb84ae93468bee5e7ee5d140cd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **462.5 KB (462505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:328e73d5f62a33f0972c5dcd436b9cd079cd8e00eff9199ecaa406df2f3ec6d3`

```dockerfile
```

-	Layers:
	-	`sha256:959dd50f7a2b1b7aea8dad2a9144e903139d4c181cf813ce7ac8416aa0aabaab`  
		Last Modified: Tue, 08 Dec 2026 22:23:24 GMT  
		Size: 454.2 KB (454237 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cdefb875b1dd7a8d64a7475875d4535bf6d8c8639f487bfbbe310f6333e514b6`  
		Last Modified: Tue, 08 Dec 2026 22:23:24 GMT  
		Size: 8.3 KB (8268 bytes)  
		MIME: application/vnd.in-toto+json
