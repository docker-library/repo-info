## `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:c621a8394792d03af26181e9413bc7137eed1d5e8af15a453e726f250f03499a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:2887333b98558cdc7ad096cb9b00b11dab5ea6a545c231d4595031b8b90d13a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.7 MB (240703410 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1cb134c5ea28dffd7e09ea0dca085e974f39edd8299743c59a2aff591f7f555`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:31:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:31:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:31:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:31:02 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:31:02 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:17 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:31:17 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:31:17 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ad601986ed22139caa8d9b8bacf8e74e3eb3a7176387411508b8112c1d02e4e`  
		Last Modified: Wed, 02 Dec 2026 06:31:38 GMT  
		Size: 145.9 MB (145945796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a455dc9075cb583c3c75e902fd77e54d9c1f7e568ba43b9f78ce43c52100fb8a`  
		Last Modified: Wed, 02 Dec 2026 06:31:37 GMT  
		Size: 66.5 MB (66509010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09e4c6cc53062b5e20478f7bd7162a850edd7af49689c051febfee0dfea056b8`  
		Last Modified: Wed, 02 Dec 2026 06:31:34 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:1fa0f2605624d97510204ae62f61e002ab7dbf4bb7552270de81ce66e1128c77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5152068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:671362d69bb8f438778938b5c19978a4979d9259009e074b3fe91cdb4e5708bf`

```dockerfile
```

-	Layers:
	-	`sha256:2c515ce590aa8d103435998452140e220e2918a8c719f440d8b1212d412271e7`  
		Last Modified: Wed, 02 Dec 2026 06:31:34 GMT  
		Size: 5.1 MB (5137649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab872a4484796223dbc0def48a884407844ec228dfb1dbcfb9c4ae0529b1ff6d`  
		Last Modified: Wed, 02 Dec 2026 06:31:34 GMT  
		Size: 14.4 KB (14419 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:d74adef81701bb983dd3e8a4aa88fec932e554419d8feeb4ffa83093fa100767
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.3 MB (237306103 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4541ba2417d7f38f7f344019093f43b28aac2e4912d20f1c1f19a899f8ce889`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:31:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:31:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:31:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:31:22 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:31:22 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:31:37 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:31:37 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dde7ae477fc514d11ac9d4ebf02b18cab5c98ab42328e1d7c1dcd44eb9baac34`  
		Last Modified: Wed, 02 Dec 2026 06:31:59 GMT  
		Size: 142.7 MB (142664257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d55499ff0c77ebefd8bde5b7816354bcfa208237ee1c041ab9db2688cf5abfb1`  
		Last Modified: Wed, 02 Dec 2026 06:31:58 GMT  
		Size: 66.5 MB (66496898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:800ba21a7dbddc866571bb95569f338496061952de5ccb830839315c529433ff`  
		Last Modified: Wed, 02 Dec 2026 06:31:55 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e92caad78168bc4c8cbcd841fc3e436712fba5e779cc9ffb307d707b887dfa26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5158567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9af5f4e6e5684df47381d320c7baf7d235d362da83bb570d2d0a059a992fba8`

```dockerfile
```

-	Layers:
	-	`sha256:b2ee3e5f404eef79230b9bbf805ef5d98214f1df627f208d42da4037c4961f90`  
		Last Modified: Wed, 02 Dec 2026 06:31:55 GMT  
		Size: 5.1 MB (5144028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:814bc92bf0208558b2c0c49e3d8f7a55123a97e1bb8e97e357b587ca47ac031a`  
		Last Modified: Wed, 02 Dec 2026 06:31:55 GMT  
		Size: 14.5 KB (14539 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:992f733daba534b90e1c8c350e3af8cdf07fff3ac0f0ae512e6aa26019475ef8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **236.8 MB (236753320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b300725fc1be441b3d4b83dbbc7fe1ced5ab62153948d0d7c917b83261fc7f2`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:53:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:53:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:53:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:53:50 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 07:53:50 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:02:57 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 08:02:57 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 08:02:57 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495e9d7ec3a1ace00701ba1c61d68e6b5efa4050cfe69bcca0d62db6ac8899a2`  
		Last Modified: Wed, 02 Dec 2026 07:57:05 GMT  
		Size: 132.3 MB (132316695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cea77f15d6a02f899ac67be7877d8f2d7d75d147026da86226dace4607ee24a`  
		Last Modified: Wed, 02 Dec 2026 08:03:34 GMT  
		Size: 72.3 MB (72342480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bccdeb1c00e5abf7d47e57a53663bf9d9eac38eb1909e99537a31835ceb0494`  
		Last Modified: Wed, 02 Dec 2026 08:03:32 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:31447db5b9314c4e17bab7131c1935768f21b4204a81bc3ecb698c746d3a5e2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5155415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fef447522fa499b0c8f7cef18e024f169e8e96a4cfcecda67e25b30276a4f699`

```dockerfile
```

-	Layers:
	-	`sha256:261e4348a2c011d6829ba5bca10ee2a1b8955bbcef04fd8844090daffa2c1819`  
		Last Modified: Wed, 02 Dec 2026 08:03:32 GMT  
		Size: 5.1 MB (5140946 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:19026c846db98ca46df77df6344c6b1b5cd8f0766f75670694ba7b7f62c8200b`  
		Last Modified: Wed, 02 Dec 2026 08:03:31 GMT  
		Size: 14.5 KB (14469 bytes)  
		MIME: application/vnd.in-toto+json
