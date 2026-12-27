## `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm`

```console
$ docker pull clojure@sha256:266b1eafa59b54b9657404e2eda99a1ffc66392c7d0e2a049f1700df2cb7e7c8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:6d10ad3814c7be29e169c1d20e3d69a265aedaf8446d1d05555f382814b6ac81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.3 MB (182307523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d30ad8c4c795aa8252e7535bca664253caa93f5900dfb41ae39f429657a4b0d1`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:09:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:09:10 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:09:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:09:10 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:09:10 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:09:25 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:09:25 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:09:25 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5271e08ee2b281771004013db19ee48dc0c1dfcd350d5d8225f61054db3c203`  
		Last Modified: Sat, 26 Dec 2026 23:10:10 GMT  
		Size: 55.2 MB (55210252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:562d73c10eb417d379b339426d006e1584226c3193ef7264f354de60f4a917d7`  
		Last Modified: Sat, 26 Dec 2026 23:10:11 GMT  
		Size: 78.6 MB (78562850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb3a522e50310ed22c0bd61f0f04439129c90e2de56a99c369b02ee5cf331d29`  
		Last Modified: Sat, 26 Dec 2026 23:10:08 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:5eea6437d4b5dcd19f3d36658e682e8ede496d68638a3fab41aacc0742f1dd4f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7565111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6d52837f28917af466ad9b2cef6ab2297648cc73d7ef0fee7795d202804db5e`

```dockerfile
```

-	Layers:
	-	`sha256:286edfe38804c9da8278e1fb7c21f4f1a0bffacea69bae6e63d9e195c62b88f9`  
		Last Modified: Sat, 26 Dec 2026 23:10:08 GMT  
		Size: 7.6 MB (7550763 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae6ca4aadbdf41366e9c007efbc6b3562ff38ce551436885a469f8c5e3e08e9a`  
		Last Modified: Sat, 26 Dec 2026 23:10:08 GMT  
		Size: 14.3 KB (14348 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:0c10b8782288b8d21966cecc5c3ee8d7a31af1980748a41afe2f6feb02f43baa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.3 MB (181298201 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b50b509ed37e1ac6c688d676a1255e66cdb948468151463985a3f30afb842902`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:14:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:14:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:14:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:14:09 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:14:09 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:14:26 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:14:26 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:14:26 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:547f4bf0eff62b16866ea36cad329422aba238787103163daa40cf826d06755e`  
		Last Modified: Sat, 26 Dec 2026 23:15:15 GMT  
		Size: 54.3 MB (54306538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9ab87d907b425f8c247be18f35f78b045809634b49c20e12283dd56b93bd938`  
		Last Modified: Sat, 26 Dec 2026 23:15:15 GMT  
		Size: 78.6 MB (78559681 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a94f67b48fdeb53bcdf46570d2e844f53403ace4982a5b8fe16717ec43fd0349`  
		Last Modified: Sat, 26 Dec 2026 23:15:13 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:075559410493738a104a7a8cb2ba55d148aa1b11487437cb36b5a1b46b6dc747
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7571691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64c6ed3ebd1ee605eef92d4b020e382ddb37654c43d23b42b895beea367d3cd8`

```dockerfile
```

-	Layers:
	-	`sha256:5717fc6fb3846925e50c63b3b8c9c092225aa4497c84e8855d92bb9d9c25aab5`  
		Last Modified: Sat, 26 Dec 2026 23:15:13 GMT  
		Size: 7.6 MB (7557226 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1d78abf825b8116bb726e7f4c430ec2c8f9faf4da22916beb4c6d5fc75085f31`  
		Last Modified: Sat, 26 Dec 2026 23:15:12 GMT  
		Size: 14.5 KB (14465 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:8d2828ced7997668a176c1b21f8357624e4b87460cc519d5cb3c139c40d6da20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **189.5 MB (189476247 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c9c6ac5c81373b6b5cfcde435bf0de6cef3dab4287a5ce75af0fa61b278e062`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 09:55:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 09:55:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 09:55:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:55:24 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 09:55:26 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:38:55 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:38:55 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:38:55 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2d5d9ecdb968da75311efe0bcc636f13e03c805cfd6338a26077fa4140b5a3c`  
		Last Modified: Sat, 19 Dec 2026 09:57:51 GMT  
		Size: 52.7 MB (52706484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29fcb251059e4b6bda55a1e26fafb2302a9b47eff16cb3d358362de1ec032ef8`  
		Last Modified: Sat, 26 Dec 2026 23:40:42 GMT  
		Size: 84.4 MB (84402323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2b3b760957d1e0c8ebf8d01df5998a6085fb171e27c8a8d04e15d1686aa1c43`  
		Last Modified: Sat, 26 Dec 2026 23:40:40 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:03581560c64dfacb97fd3d04a7b641ba85862e7778ba5acce35550467eae6c0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7569889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17406050ecf16ba9d506d033809001341e46d2f52f9a6943c10cb01ac766944c`

```dockerfile
```

-	Layers:
	-	`sha256:a69b49ab27c0bb71b8d4106f6527e28a57a55e14bf399738a61af8fd745ea3b5`  
		Last Modified: Sat, 26 Dec 2026 23:40:40 GMT  
		Size: 7.6 MB (7556448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db82197e5fb45ccd95e1230d9ec1be1694971cf3bcc131bf96bcc2b3fd0762e0`  
		Last Modified: Sat, 26 Dec 2026 23:40:40 GMT  
		Size: 13.4 KB (13441 bytes)  
		MIME: application/vnd.in-toto+json
