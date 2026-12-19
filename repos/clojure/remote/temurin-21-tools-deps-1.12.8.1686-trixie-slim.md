## `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:b8cb24f182970137d68755f1f7c0669d46091867ee60c1eaf0dd5c687f12a5e1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:92950671a9ac723f7400318d847ef6723169233e199455babd7ef3fb9b9ab450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **257.4 MB (257362350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c80542422ddf9ac931cc33e84c0f5656784131c92c49282fd02f9a1b574cb78`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:16:20 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:16:20 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:16:20 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:20 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:16:20 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:16:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:16:36 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:16:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:16:36 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:16:36 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37fa5f1be3d4e664c38014955d10ba4e54c3cdbfa065f0e538e095bb157f9cc7`  
		Last Modified: Sat, 19 Dec 2026 03:17:33 GMT  
		Size: 158.4 MB (158440938 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2a5d982425f27e9066879d3867b9081c09df7adc9694708058c1163379c83de`  
		Last Modified: Sat, 19 Dec 2026 03:17:30 GMT  
		Size: 69.0 MB (68990058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bec1be317fbe7c80cbef3d1e7670f782b9fb461bceb17ba100c5360bcc449ce`  
		Last Modified: Sat, 19 Dec 2026 03:17:26 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa86c0105997b442c4064cce6aac5fff2bc9fd34c059600692af055bc414314a`  
		Last Modified: Sat, 19 Dec 2026 03:17:26 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:f37a3a824414af3b38a168e24113940d0886eb4d791eeb85bf468ea7ddb82c4c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5323296 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81bc33d2f4a26248ede4d32640bf046eb73136b6b39c981084196817728e87c3`

```dockerfile
```

-	Layers:
	-	`sha256:a9e9533a98b801037eb80feaa921d101f7211ea25b084209e16483d8d5408a29`  
		Last Modified: Sat, 19 Dec 2026 03:17:26 GMT  
		Size: 5.3 MB (5307330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0a5dfed998d241e27f4d629b6db3e50a0f7fbd9d59d5dda50659d01b2c5e69c`  
		Last Modified: Sat, 19 Dec 2026 03:17:26 GMT  
		Size: 16.0 KB (15966 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:3056f7a5c34f2f38c139b2cfe618c712bbde87a78733485619c8006b9377b3bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **255.8 MB (255816665 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3a1a19311c2609ab4ee826960964f3457d42b541f14b0a2965379b548332731`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:25:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:25:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:25:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:25:33 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:25:33 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:25:51 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:25:51 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:25:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:25:51 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:25:51 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:184ba9c0e9bae2b7a3f46dce9ba2cdfdc2e996ca840d0db5c6cddaf8200414c3`  
		Last Modified: Sat, 19 Dec 2026 03:26:48 GMT  
		Size: 156.7 MB (156720640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4129f9d749114ad83111e92a00f9bcb38a2a4a28ad61a727ae83be499afc5f6f`  
		Last Modified: Sat, 19 Dec 2026 03:26:47 GMT  
		Size: 68.8 MB (68810196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e5cedeb5a395acf61688eaeea29d43911ebb30064d94eabfd4afb065713f642`  
		Last Modified: Sat, 19 Dec 2026 03:26:44 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7381b999589b8e57a93357545e80d9f6642a2f69810b1dbc963ec50b1553f210`  
		Last Modified: Sat, 19 Dec 2026 03:26:44 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d867a412933aae4b26394890d7f5f373115115dcf7147c7f1d50486f149cb60f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5329203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01bbcbf7fb6fd55338145b67081e318b12864f131bac28f02c0bf5bcb6b838e8`

```dockerfile
```

-	Layers:
	-	`sha256:210acb502aea11d212869d29879819a561df623414096886cf0644c93b7844ba`  
		Last Modified: Sat, 19 Dec 2026 03:26:44 GMT  
		Size: 5.3 MB (5313119 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4c6afa2c9f985c9f28fd21845d456901e8d92fc0022ceb0b13b3ec2b35c7ca56`  
		Last Modified: Sat, 19 Dec 2026 03:26:44 GMT  
		Size: 16.1 KB (16084 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e971a4ca2e80af8e0c10b005404db094c9cc06282ff56c13d301274258af97e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **268.9 MB (268876897 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a57e46e01fe29d585a5be5f8d6f02642342e7423d5a46c504773eb843dffb75`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:01:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:01:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:01:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:01:43 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 23:01:43 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:45:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:45:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:45:35 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:45:35 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:45:35 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19ab13fd8982888e64be1861fdc42359a17784799782c6bbb677b856aab43cee`  
		Last Modified: Mon, 30 Nov 2026 23:06:44 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0a5e57a46e473bcbfc946928a47e1d9e80198c0069825dc91496a478b58e79d`  
		Last Modified: Mon, 07 Dec 2026 21:46:14 GMT  
		Size: 77.6 MB (77626263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0cb87528f7dacda572a3dce9a97bca1cbd290bc7fd0bcaf8dc861ffc2af4fa1`  
		Last Modified: Mon, 07 Dec 2026 21:46:12 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:267af09356f8687caf0fe186a7f7440b0c9b3d8d25fbc9760e9a1312c0349844`  
		Last Modified: Mon, 07 Dec 2026 21:46:12 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c4c27689884770f71ba415de0d4bf4521ebd33700eea33de2ed01a8cd20018a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5283109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a066e00f196cc1afecfdc1a83c0ebafa968791a117dc7eba9f418b3cad6a52c`

```dockerfile
```

-	Layers:
	-	`sha256:2222133a2e22bef26d6a8bb0241ea466a6144883eb0d3c9e839dd40b003ed8ec`  
		Last Modified: Mon, 07 Dec 2026 21:46:12 GMT  
		Size: 5.3 MB (5267096 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14a7b74cd59b59910222fc2ea4e980834b48be8ea06b8339554becf3048aab24`  
		Last Modified: Mon, 07 Dec 2026 21:46:11 GMT  
		Size: 16.0 KB (16013 bytes)  
		MIME: application/vnd.in-toto+json
