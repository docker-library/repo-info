## `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:c71eafdeb41dc9950633383356198e7f41bccee5dd7817db4cecf208570209c6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:93447d343f490c347d72977ba2d2b6d4e125c382cd22071485910f08802d8087
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.4 MB (188409553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1422470ad631a2916da1900cec2c870e1aebb19e29148a644dbfef2516598187`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:31:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:31:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:31:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:31:02 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:31:02 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:16 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:16 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:16 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:16 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:16 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:780af7de996258a75ee47eebc77c323cf8c44b9e5006f52c3a51df4ae2baebcd`  
		Last Modified: Mon, 07 Dec 2026 21:31:36 GMT  
		Size: 93.6 MB (93649636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a9a2689ddb0dfd8b7e70d49d55ce850dd41c90fee33e2e88e7f63ec71449f1`  
		Last Modified: Mon, 07 Dec 2026 21:31:36 GMT  
		Size: 66.5 MB (66510418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c502d4c8daa905f116db25f1954c3a820d29847f082ebf6553ad20b4740028a`  
		Last Modified: Mon, 07 Dec 2026 21:31:33 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea0c0090d07a6e75b575cd2a31545f5e0c196d4cf4ced0aa28d6e1b42d9261bc`  
		Last Modified: Mon, 07 Dec 2026 21:31:33 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:5daed567fd049051e2cd1824bd248aab07baaa944b2399f3b565ed6d5bf02cae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5097761 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fccd5632bec11f3b156aead7267079284f00633bc7b2113a52347b95eebe2641`

```dockerfile
```

-	Layers:
	-	`sha256:5bd466672848c30d169d27d74134ae5c207d4f7085cb61a326452b3806091d91`  
		Last Modified: Mon, 07 Dec 2026 21:31:33 GMT  
		Size: 5.1 MB (5081779 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1cf8b2c4cfc1643f947d39e320519263e83c0e48ab138401edbff1e9475e4941`  
		Last Modified: Mon, 07 Dec 2026 21:31:33 GMT  
		Size: 16.0 KB (15982 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:233f5ee4c5705cbf40012c21bc2e4ec7d6aed2c5f9d81e7ea89090fcfd2610aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.3 MB (187304754 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4913a855c010bd9834af120234da65a1726af9622a7caab5ddfba27115f8631`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:31:00 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:31:00 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:31:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:31:00 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:31:00 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:14 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:14 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:14 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:14 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:14 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:239a464ce2d7cf63831270652a93135ca6d4b22b68227c48a5eb212602143acb`  
		Last Modified: Mon, 07 Dec 2026 21:31:34 GMT  
		Size: 92.7 MB (92662950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a3a917f5a86fbb4b2cf4f12526b5e2d3ddeaa59a0643114e4480285e55bfaf8`  
		Last Modified: Mon, 07 Dec 2026 21:31:34 GMT  
		Size: 66.5 MB (66495960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b723f23bed4383851faad63e792f455d34ebcc366158a1f158324e6c9577598`  
		Last Modified: Mon, 07 Dec 2026 21:31:31 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb7a1e2eb70a343c9c8042e0083a469fd5a4485b435328c8e521471c62ef6774`  
		Last Modified: Mon, 07 Dec 2026 21:31:31 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:80f3998281893a08ad2a48dbb933321d8336db6386de0b44233413eb1ad46c0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5103638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9a29fe226be1ffc6c06a9fa8a9facdd2e837b5d745e69a2128bc54adc9eee72`

```dockerfile
```

-	Layers:
	-	`sha256:4ccd77938a739a1f154c1cc706f60790478e1cac8f869890ab08c79d0d109e3b`  
		Last Modified: Mon, 07 Dec 2026 21:31:31 GMT  
		Size: 5.1 MB (5087537 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1cbb5d6997e834fb4dbaca72959ac254609eb0c9a3bc90087e4e544152efbb80`  
		Last Modified: Mon, 07 Dec 2026 21:31:31 GMT  
		Size: 16.1 KB (16101 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:9508a7ecd3730d18b0346dafc455154a8634755352beb0573770e67b0644140e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.4 MB (196362857 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9fe4d4e1119e94fe36821b4007148abc9a4479c2bb67f6c7b23311bdbc18d38`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 23:24:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:24:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:24:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:24:33 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 23:24:33 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:51:45 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:51:45 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:51:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:51:46 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:51:46 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84ada467e15cfebf01bdaba8cddd0a4b267eefadbe3fcbec0e179b4711d3dea1`  
		Last Modified: Mon, 30 Nov 2026 23:27:30 GMT  
		Size: 91.9 MB (91933301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4580adcb7a03c4bfba66c7eb8dcd4b6e09acedad2971b73b14f23f9a7c201ef`  
		Last Modified: Mon, 07 Dec 2026 21:52:24 GMT  
		Size: 72.3 MB (72334515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ee2ed0dc2c2cc024ac634470afa35fb4e29e0897a51d2c7a76b3bee802b951c`  
		Last Modified: Mon, 07 Dec 2026 21:52:21 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93bc6e050b46dba6a77e2dd6eb1050e9a9fdcb8d96680bc7e3656c772f60f37b`  
		Last Modified: Mon, 07 Dec 2026 21:52:21 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:2d0f3fc32833783b94c5b247c917ad2a2c8fcbbb04e5fdc14edf17902cac7959
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5085042 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06cedd06269e1d20444aeffb798b3c63bd9521324a3a05e47ac490a43e26bb71`

```dockerfile
```

-	Layers:
	-	`sha256:9c29bc7ab71e70f5e7fa14c12becfbe4e9c4fb9132bf4018057f621f783e2569`  
		Last Modified: Mon, 07 Dec 2026 21:52:22 GMT  
		Size: 5.1 MB (5069012 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ff9ef5cb8bf6a83da53a2bb311409bae82c222ad1cd69ec672875e49f3a23d4`  
		Last Modified: Mon, 07 Dec 2026 21:52:21 GMT  
		Size: 16.0 KB (16030 bytes)  
		MIME: application/vnd.in-toto+json
