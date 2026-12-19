## `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:b1d40b5af2825d17f829a8a931130a64949c4d5785de1ff0743ac2358101d3a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:e8ed9d90cbd2b14a5a03434b48a8436e6b1cba6a917c3904a2f5f405c85d2cac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.2 MB (219153492 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0e06af0384ea9524fc5f1b201e83a3851741f0c82be80878664f487b22df164`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:17:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:17:44 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:17:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:17:44 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:17:44 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:17:58 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:17:58 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:17:58 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:17:58 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:17:58 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a6ad7d316011820be87153cc372f92641794225fd99cd08b6e092e441d6fc6`  
		Last Modified: Sat, 19 Dec 2026 03:18:51 GMT  
		Size: 92.6 MB (92613944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a902e5a42f251054e26747cbb5b2938814ac5bc7af313a7a18b5eeaacb503b2d`  
		Last Modified: Sat, 19 Dec 2026 03:18:50 GMT  
		Size: 78.0 MB (78004229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae1a1aa7038ad7a3c087414e569d1e951ab1eceda2e7ca1882da8de6c0ac9fe2`  
		Last Modified: Sat, 19 Dec 2026 03:18:47 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a5c2c3a4997905eafa66a82896ae322b2e2529e6e3353388d42d14c1f2c44d6`  
		Last Modified: Sat, 19 Dec 2026 03:18:47 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:28ebbf2c78ab67480edcf8cac6507f6234cfc079370105a453686bcd7e934f1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7408943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3874a543f72605f11cbc384c2ed48974cec8873d41e01985547c6ab5378cc99b`

```dockerfile
```

-	Layers:
	-	`sha256:78850298d379183ada483ec7aba7f495ceb5c92b3657f0d9b25e03bc86c3ac0c`  
		Last Modified: Sat, 19 Dec 2026 03:18:48 GMT  
		Size: 7.4 MB (7391018 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:182fb007d0145690586853adcfb20ef3765cf5286834645ae36b8e0f4c1be663`  
		Last Modified: Sat, 19 Dec 2026 03:18:47 GMT  
		Size: 17.9 KB (17925 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:a12625e70f2df88e7ca80dfaa72c52517497adcd78b667bbf160b5f95eda3e36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.0 MB (217971670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82225124f726537bf91f880ce5eb6cec0284796d1919ceaae5a91328981b4037`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:26:32 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:26:32 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:26:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:26:32 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:26:32 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:26:49 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:26:49 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:26:49 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:26:49 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:26:49 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62aa0c9811c4d4c1883da73d12ebb5a0e41f69a1fd68753f5a9cf54b58d673a4`  
		Last Modified: Sat, 19 Dec 2026 03:27:41 GMT  
		Size: 91.6 MB (91553897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2e7b0291ff14271e30f3117364aeededa659a4019466cd3872ac01e1ba95dd3`  
		Last Modified: Sat, 19 Dec 2026 03:27:41 GMT  
		Size: 78.0 MB (77984894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d9b0a56f548f27bd0224f741b99fe6d99da46b3a50573d263a9fb40b1907c64`  
		Last Modified: Sat, 19 Dec 2026 03:27:38 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4012dc792cd7e3be909e09b52abda5a3c43dcce0bf059c997e5fd930a9fb21b`  
		Last Modified: Sat, 19 Dec 2026 03:27:38 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:9fab1636e3694dec1df6900ebd5cd024a05943c47d357fe4f82d41a8e278285d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7414965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:424cf1862157710b6b9dbb6dcd669b719592d2f6701be29d4f342c7889d9a62f`

```dockerfile
```

-	Layers:
	-	`sha256:ae8f9f307db2c8bf043261ae38433dcb2133c4992da3ee4fe3c89668a49171a5`  
		Last Modified: Sat, 19 Dec 2026 03:27:38 GMT  
		Size: 7.4 MB (7396850 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0df0450a994351e6807d5c1052a019c12f9fc185f2b740e32be757789bc76cdf`  
		Last Modified: Sat, 19 Dec 2026 03:27:38 GMT  
		Size: 18.1 KB (18115 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:d4f3dd85b4c2cea0e53c9b5a7d2a478e73e9e01da55b0367ecade9d758170c1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **226.3 MB (226310641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:217c7d977889a3ef41b5b46ed413daa7039596d007f30a34264715277d9552c5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 09:55:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 09:55:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 09:55:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:55:26 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 09:55:27 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:51:37 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:51:37 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:51:38 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:51:38 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:51:38 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af1dc1c74d5efb29579b5ed2d14d7397d156f731852d83dcfc881f18870dc8cb`  
		Last Modified: Sat, 19 Dec 2026 10:00:15 GMT  
		Size: 90.1 MB (90119584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e053c1f598ddac5a6d1b57d51e41956fd3a7f478088dd22f1f77645cc58ee93`  
		Last Modified: Sat, 19 Dec 2026 10:53:27 GMT  
		Size: 83.8 MB (83822722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a85f48a5b2cc59bfc2b063d2a11ea12cb2402185e80287531eb0dc01f411d5d1`  
		Last Modified: Sat, 19 Dec 2026 10:53:25 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3afd986d249f108ab1396f588e1098bde33642bf315d16b2931d6053a7b8243`  
		Last Modified: Sat, 19 Dec 2026 10:53:25 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:8042c941af0bcb62579300e7bd48b7beb0dbffa1769a23434f871bb9f115e01b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7395065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2742dd7c03583267c5c2abe867d84d697e6b3b5fc10c1f606e55a0ff2f7bd45d`

```dockerfile
```

-	Layers:
	-	`sha256:1301e5dfc7f3ca043f8b65ad8738146f44edf5a76ebe80d26073a7d3b1bd5967`  
		Last Modified: Sat, 19 Dec 2026 10:53:25 GMT  
		Size: 7.4 MB (7378009 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed98db3436deb198931d99c6cb54e02e240d555010b26e2e8261adb2e76753f8`  
		Last Modified: Sat, 19 Dec 2026 10:53:25 GMT  
		Size: 17.1 KB (17056 bytes)  
		MIME: application/vnd.in-toto+json
