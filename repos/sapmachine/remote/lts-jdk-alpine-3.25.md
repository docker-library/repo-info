## `sapmachine:lts-jdk-alpine-3.25`

```console
$ docker pull sapmachine@sha256:26c08a4c6508a842010814c96f0dd5ff04ed0d802c23835ac3a88f6b93b79892
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `sapmachine:lts-jdk-alpine-3.25` - linux; amd64

```console
$ docker pull sapmachine@sha256:669103138f15e4bededcb0cd3ccedcebbc08ce4f873aabd8241afb598fc572a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.4 MB (142379638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:141951e346cc3bfb0f8f32ae175e30d47b7e665499a5f68cbfdffef802a320a3`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:24:14 GMT
RUN wget -qO /etc/apk/keys/sapmachine-apk.rsa.pub https://dist.sapmachine.io/alpine/sapmachine-apk.rsa.pub &&     echo "4444e47cabf35695f9406692848de191d3b7cbd47dcdc1ffb62f4f70aea06e89 /etc/apk/keys/sapmachine-apk.rsa.pub" | sha256sum -c - &&     echo "https://dist.sapmachine.io/alpine" >> /etc/apk/repositories &&     apk add sapmachine-25-jdk=25.0.5.1-r0 # buildkit
# Tue, 08 Dec 2026 22:24:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-sapmachine-jdk
# Tue, 08 Dec 2026 22:24:14 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4dc5170bca62d73a1893c04abbe7c186220a33c3fb84fa312cca30e989cf818`  
		Last Modified: Tue, 08 Dec 2026 22:24:31 GMT  
		Size: 138.5 MB (138509554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-alpine-3.25` - unknown; unknown

```console
$ docker pull sapmachine@sha256:d020508d787198d1f742066c8d2c7645f31e8735e1d8a90a68e1c8b21b1b9338
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **465.8 KB (465752 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:980ce8cd3466d24354b522386aa9c220887239aa5408b6265b50eba72dc4b1f6`

```dockerfile
```

-	Layers:
	-	`sha256:f7b31e3bbd7737b9f635ef34e383d71348b3b5f07588c9e7a95f8e04040dc2ab`  
		Last Modified: Tue, 08 Dec 2026 22:24:28 GMT  
		Size: 457.5 KB (457469 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:710afd5e66f18a21f47e762718a47df1fc5cf0c0fcf4bbc4ee851ba10c8ac571`  
		Last Modified: Tue, 08 Dec 2026 22:24:28 GMT  
		Size: 8.3 KB (8283 bytes)  
		MIME: application/vnd.in-toto+json
