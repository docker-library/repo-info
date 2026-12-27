## `amazoncorretto:8u514-al2-generic`

```console
$ docker pull amazoncorretto@sha256:845b4d997a67d47f53528515ffd9633a0d15d1174bfca12d0db5acf3c4946aba
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-generic` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5f459f8b34bc37feda64eee55b3b206de3bf61186ac73040263a16d88257cc12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (123007177 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0db70dc73e7237ac7206d191bc41507298a1d76d6ac47d00895cae22165efcfb`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:09 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:20:09 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 26 Dec 2026 23:20:09 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e9d25f1a8d5a1aefc29d4f351e87526c7c023d55b9589217ae1f9434ae85e2d`  
		Last Modified: Sat, 26 Dec 2026 23:21:03 GMT  
		Size: 60.1 MB (60059143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-generic` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:28ca02e17ce3e98b0030c47c4ab4c1d7e0433bdbfce9ac0c5f035b8f266f10d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:189384e63c30ed030fa03ab0acd69a78894fa6554ac8937bd0b14517b3801342`

```dockerfile
```

-	Layers:
	-	`sha256:5d476c806f055f6415a6bc85d7a537dc16a3408a804c09dd8b046e3959906949`  
		Last Modified: Sat, 26 Dec 2026 23:21:02 GMT  
		Size: 5.4 MB (5401758 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:413f28ecef5607825618bae12bbd81d88ce50ca293f4582134c7467619e68de6`  
		Last Modified: Sat, 26 Dec 2026 23:21:01 GMT  
		Size: 10.9 KB (10909 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-generic` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:bc2e42e2287424bc38189ea67623f197f72b030b2483836f54e4922a3acd83dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.7 MB (124698473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4bb538fcb7034f30a5da4b62970a4459bb715abd5114a1296fc7369a32d64b7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:26:48 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:26:48 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-1.8.0-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Sat, 26 Dec 2026 23:26:48 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:26:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:325dafa24aacf13b3af26ec6389fc7ee7758159a81cf0445384ae54a9d04e1e6`  
		Last Modified: Sat, 26 Dec 2026 23:27:30 GMT  
		Size: 59.9 MB (59914555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-generic` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7ad24a93a829b42a6338820de47b68a9bb923345b4784bf2125cd0f5db85a214
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412369 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:326e97646e1810dcd367ef67d5455f6a206f23aeaad8036cb95308293291ecf9`

```dockerfile
```

-	Layers:
	-	`sha256:a18645fafb38e9efa957a8db8e9cc6946b57b3f35873d59edd15800ac91cebb9`  
		Last Modified: Sat, 26 Dec 2026 23:27:28 GMT  
		Size: 5.4 MB (5401320 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c53d7ebd0dd1068a79edfc8b380e841d3068d8e3de2d30940d963bcb6ca68275`  
		Last Modified: Sat, 26 Dec 2026 23:27:28 GMT  
		Size: 11.0 KB (11049 bytes)  
		MIME: application/vnd.in-toto+json
