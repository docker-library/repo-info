## `amazoncorretto:17-al2-generic-jdk`

```console
$ docker pull amazoncorretto@sha256:d5f4146aa8895bebe17026d9b49b6341b54a30bd0c6bb4409119a416e6191716
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-generic-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:334ee3892333c42235c99b7994cb6baf86b0dfb6fcc0c15e15893cf84fcd4434
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.7 MB (215698409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa01c7237b6c6f589a2cfc995dedec0436d90bbc25ab7c1c25a7b716deac8e06`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:32 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:32 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 01:10:32 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11d322a941bc849a1505c95a5bd010a08450756211c3abeedb907c18e7aa15aa`  
		Last Modified: Fri, 04 Dec 2026 01:10:53 GMT  
		Size: 152.8 MB (152767798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d4b9f745d2e8ccd6a9eded70398511bba5ba7b936a626dcc7514d8a89a732502
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5547253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e6cb348abc503b186eb8134e31a673297eaf3e01078832fba7df09703f082ed`

```dockerfile
```

-	Layers:
	-	`sha256:55474fe72ec258cfc5bb3961e0d90ea2bd92cafa8b5d8e907260ba9e22547034`  
		Last Modified: Fri, 04 Dec 2026 01:10:50 GMT  
		Size: 5.5 MB (5536343 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:043751ce1f9cf22c6a7b8ebce494a7975dcb105857c1b77ef99a7319619ef7ca`  
		Last Modified: Fri, 04 Dec 2026 01:10:50 GMT  
		Size: 10.9 KB (10910 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-generic-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f69fc22dac53213b16be654dcc3a16997cf1fed82308c803a8626a4927a64602
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.3 MB (216283184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e891c3ae72d22aa6cfe87d703ba5e8aefe77e7f1f924b6f32e5160f065f335b5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:07 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:07 GMT
# ARGS: version=17.0.21.1.2-1
RUN set -eux     && export GNUPGHOME="$(mktemp -d)"     && curl -fL -o corretto.key https://yum.corretto.aws/corretto.key     && gpg --batch --import corretto.key     && gpg --batch --export --armor '6DC3636DAE534049C8B94623A122542AB04F24E3' > corretto.key     && rpm --import corretto.key     && rm -r "$GNUPGHOME" corretto.key     && curl -fL -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo     && grep -q '^gpgcheck=1' /etc/yum.repos.d/corretto.repo     && echo "priority=9" >> /etc/yum.repos.d/corretto.repo     && yum install -y java-17-amazon-corretto-devel-$version     && (find /usr/lib/jvm/java-17-amazon-corretto -name src.zip -delete || true)     && yum install -y fontconfig     && yum clean all # buildkit
# Fri, 04 Dec 2026 01:10:07 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd6ab596ed259823a12fef933e54db6ad2d6469b3defe5966eae8d51d3db0d0f`  
		Last Modified: Fri, 04 Dec 2026 01:10:28 GMT  
		Size: 151.5 MB (151506531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-generic-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2830b241fa01e5c6346f1033eddd4cb09626eaf84c9694ca1334530d03369b55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5546070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:867c74177b6e85a90ab510091475ef22e5d54748f564821ed8190f5439b9aed9`

```dockerfile
```

-	Layers:
	-	`sha256:8d1f6102f85330abdcdecdd52f29b36cea61034b42f920f8b2d3d620f5ada78e`  
		Last Modified: Fri, 04 Dec 2026 01:10:25 GMT  
		Size: 5.5 MB (5535020 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f6104f66cb0b6f0e2648d8c1a695eb81e2c4d991b32026945e1a908138fa7f70`  
		Last Modified: Fri, 04 Dec 2026 01:10:25 GMT  
		Size: 11.1 KB (11050 bytes)  
		MIME: application/vnd.in-toto+json
