## `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:6436e505d9e71187d19d7c3769fa05ba0ba208af998f1c918a61cd47353e5078
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:88231d5990f6f67f5f3f1c39c032d2f369945c8fda3eef579727e77138264c1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.5 MB (272477013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e2439a7a11cc810fe9b19e24e231ab27dc33a048d54df4971f20eaf4e565545`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:30:54 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:54 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:54 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:30:54 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:08 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:31:08 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:31:08 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acce5394044b3afb76d963346d215c5ac015bff6b493683b5e1627fc2b1b6f27`  
		Last Modified: Wed, 02 Dec 2026 06:31:30 GMT  
		Size: 145.9 MB (145945796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f4d9cdb6e9f6a2954edc2dc20123d72bb3e8e897efd507140c70653a6a4fe00`  
		Last Modified: Wed, 02 Dec 2026 06:31:29 GMT  
		Size: 78.0 MB (78004193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62bbf7a3753c2ba49c83b9315c5f18c0d257eabc1336ad3e82bbc4be570b2e84`  
		Last Modified: Wed, 02 Dec 2026 06:31:26 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:a6c93c6e0177a9d82edd19acc31c7595bb01548f79cb0caa47ead18f263be320
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7412540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c42b9d31da87193930faf26ff1537c39c691a7a7df2b995626a0e9567858101a`

```dockerfile
```

-	Layers:
	-	`sha256:b0fd7876dc80a9f13ce0b46494352da18745315f0fd242f8b22ef3719441f756`  
		Last Modified: Wed, 02 Dec 2026 06:31:26 GMT  
		Size: 7.4 MB (7398177 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4835054b104c156a957ef0dd53ae57f0a1e4d632ecd42d2283e492773e77514d`  
		Last Modified: Wed, 02 Dec 2026 06:31:26 GMT  
		Size: 14.4 KB (14363 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:2151de3fbc253a21b3a1d82c01c1dd0cee9a87e721ccfe3934fa5745c05beb15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.1 MB (269063315 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bec6615c52b9d0b6d828f6ec9d0c44c8550a96ca6c122a1d91edc60ea88140aa`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:31:20 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:31:20 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:31:20 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:31:20 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:31:20 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:35 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:31:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:31:35 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4114252dd41cef26406c81cfd7737a2cf46b3a295c999d9af0a8ff636c3e0d01`  
		Last Modified: Wed, 02 Dec 2026 06:31:58 GMT  
		Size: 142.7 MB (142664257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25977356476f114ba05d8be90b966fbc69db831d66b39a566e73dae6b5a2a5d3`  
		Last Modified: Wed, 02 Dec 2026 06:31:57 GMT  
		Size: 78.0 MB (77986153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ccdc96c21d9bf36b45b6ae60dcf32be56faf46c9e5b4d95f8c711f2b3667578`  
		Last Modified: Wed, 02 Dec 2026 06:31:54 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:1d0efeb5cfc55a6e9e20f7a626da79196c8b7d9e3616c8c73f5bd9b36978d377
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7419039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:123bdae3238d8facf953d68dab55b3d0294f12821fe3a8d7a1aea40a4ef235b2`

```dockerfile
```

-	Layers:
	-	`sha256:6942adef744544e52fea9c6496af825dba8fc39d9a4c19126ee31004a6decaca`  
		Last Modified: Wed, 02 Dec 2026 06:31:54 GMT  
		Size: 7.4 MB (7404558 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f2cd90e633974d3b1cb1fd9de4b565b60665f2c04998026f8925e72c96840ce`  
		Last Modified: Wed, 02 Dec 2026 06:31:54 GMT  
		Size: 14.5 KB (14481 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:fc6ee0d9d4f19e8e46e0a0075e5762aaa7531b86510ab37988005e680b58bb74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **268.5 MB (268517595 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffc70f7b5747abb999643b6986088cde7a02bcecf0e835f35bfc60cfad1e263f`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:53:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:53:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:53:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:53:30 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 07:53:30 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:01:27 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 08:01:27 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 08:01:27 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a2f3a8045e4539a19bb1fd29b190ebdc41ff23674a7ac0d6a1b0bc4fa786f53`  
		Last Modified: Wed, 02 Dec 2026 07:56:45 GMT  
		Size: 132.3 MB (132316701 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ef57c9a615670228149378fc282e0d46e204c55b7f9d8a57e57b9c360d23e52`  
		Last Modified: Wed, 02 Dec 2026 08:02:11 GMT  
		Size: 83.8 MB (83831746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d15d2397606d25959a4f6333a730705addb4a6bb35a4456f32b4d27634001a9`  
		Last Modified: Wed, 02 Dec 2026 08:02:09 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:a0f671a23e752500b9621d97650d150e367dcddd819c17eeb15a5510fbe13ff0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7415939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4455cfd727a476dbaab9743544797d03ec9d899e8e92336539d76f4ea2094b5a`

```dockerfile
```

-	Layers:
	-	`sha256:ddf71222de4c8df2228e8bc2235f9bb8f15faa5ca2ae933fbeb5b6e37a6cdeee`  
		Last Modified: Wed, 02 Dec 2026 08:02:09 GMT  
		Size: 7.4 MB (7401528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c0f4f307b1b7ecf4ee5b3cce10e500c317b7cd0dc14ba04e9697fd174747422`  
		Last Modified: Wed, 02 Dec 2026 08:02:09 GMT  
		Size: 14.4 KB (14411 bytes)  
		MIME: application/vnd.in-toto+json
