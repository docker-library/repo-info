## `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm`

```console
$ docker pull clojure@sha256:0ca03aa0ac91d5da69332e4c77ff3c2c431aa74885532ea5e064b9161bd695f7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:f7a39cd55c23ff67ff5dd6db973164646bcdf62d044d41ed46deb738a272f7d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **285.5 MB (285538880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:287617da7371cde198e066c0ef631af4fe2e414beea7a0ce2ecbfae2602db01d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:12:59 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:12:59 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:12:59 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:12:59 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:12:59 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:13:14 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:13:14 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:13:14 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:13:14 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:13:14 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf4a845279f6f9e54de38644a1eb2688ee6c634829222bf9b33316be11a4e619`  
		Last Modified: Sat, 26 Dec 2026 23:14:04 GMT  
		Size: 158.4 MB (158440938 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80a80839ebac43e12ad341d55f667d7ae679fe1fc4f1e1f4d3bacad33e564978`  
		Last Modified: Sat, 26 Dec 2026 23:14:02 GMT  
		Size: 78.6 MB (78562619 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8e8cf5e4902dbbb6c0d07a1e02fc0600bd7c26d74061f3e191036af37fca77c`  
		Last Modified: Sat, 26 Dec 2026 23:13:59 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c631bfd2832157529fdafba9c6546cc048dbe38f374375cfdbf1dde88adfafad`  
		Last Modified: Sat, 26 Dec 2026 23:13:59 GMT  
		Size: 900.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:a8b53dccce6f60b6e72ae10c536a0b11f5cf8fdec0554ba1fa25e86554b24301
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7438926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c51a0dcedd46ed4c99c5344db65aa14e4d4fa5ba6b63cd13580becc7c1485bc3`

```dockerfile
```

-	Layers:
	-	`sha256:a0f9d8e70f756513b4914ab6841402bdfb88a285f83d1825d364e8c98209f5de`  
		Last Modified: Sat, 26 Dec 2026 23:13:59 GMT  
		Size: 7.4 MB (7422311 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d6ef3e490690dfb00c3e7cab9994503a3c10a74091fa70d059f3605273c7aaf`  
		Last Modified: Sat, 26 Dec 2026 23:13:59 GMT  
		Size: 16.6 KB (16615 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:6289df168ef384db87dd589828c3777fde906fedd4da6d9b9ab03b52e8d72352
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.7 MB (283713358 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0eff58828c84a3e353ef7c175abd00b9cbd5abff1ea3e2f5bc642e3a18045b02`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:19:20 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:19:20 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:19:20 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:19:20 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:19:20 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:19:35 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:19:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:19:35 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:19:35 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:19:35 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9df95c1ab74c0948bec4e8c79bf0aa94171cd199b471448373b1979dbcfc5f42`  
		Last Modified: Sat, 26 Dec 2026 23:20:27 GMT  
		Size: 156.7 MB (156720625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:531eaf7273b9cb8f2ef32ee88645c353ac149b3fad44d00b6e2eb25f7e3a7b92`  
		Last Modified: Sat, 26 Dec 2026 23:20:26 GMT  
		Size: 78.6 MB (78559852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:256c9c27918dc8682de08964698542334535925efc15f26adb9fc3e36d65387e`  
		Last Modified: Sat, 26 Dec 2026 23:20:23 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0ef70d67bba810035971f9f990505fc7b401cdcc1085be5a79f15b0bcf99057`  
		Last Modified: Sat, 26 Dec 2026 23:20:23 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:18f6af6d942455104e9e0c4311ea5fb1bd968c8a6f1db69bca081c2936b9d90e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7444855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffd3cc382682c4bce669e2f121efa0b44c7b3a4bc400809827fdd365bf2a524d`

```dockerfile
```

-	Layers:
	-	`sha256:fe0fd865bb01ce0ffe4f87693c577fd642ef91a1c8d9f8e928da7a5cc345cf35`  
		Last Modified: Sat, 26 Dec 2026 23:20:23 GMT  
		Size: 7.4 MB (7428098 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3c80651c3ff92962649ac4ab1e39a440de1e42aa26905e089b3acd758f049f5`  
		Last Modified: Sat, 26 Dec 2026 23:20:22 GMT  
		Size: 16.8 KB (16757 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:78cf4fcd61a1fcff15031e35128feab1cb806612da43b1058ce9994d1fd7f581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **294.4 MB (294366707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a35ed2ebafd93f6b7de8a4920f80cef4ad2221074cb37305bb3ce0fc0069e0f8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:30:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:30:45 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:30:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:30:45 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:30:45 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:01:56 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:01:57 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:01:57 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:01:57 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:01:57 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f5a718a1d08a4508d66b4fac3caf2f6cebb5d47609b19b52d5075f752ba4543`  
		Last Modified: Sat, 19 Dec 2026 10:34:21 GMT  
		Size: 157.6 MB (157596444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63f6779e7388e7a846b6a304028846cbee74e6c63ff2ba23423ea32b205623be`  
		Last Modified: Sun, 27 Dec 2026 00:03:45 GMT  
		Size: 84.4 MB (84401925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a7ac659983c46d48c43750bd6215ff3ba9cee8782d9593ebb0ddc18136ce1e5`  
		Last Modified: Sun, 27 Dec 2026 00:03:43 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58a97a625e761229136e772f4a9740abca6bb362217967f2cbe22492bbdc7ad5`  
		Last Modified: Sun, 27 Dec 2026 00:03:43 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:520819e32cbab7bd6cb0c5ad0544443574961ae55f4acb9737cfe95c13b3920a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7442300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24370bd789dbecbff0d73f6297c529557f8c4a265e59e4c222a1566075d7b001`

```dockerfile
```

-	Layers:
	-	`sha256:8b51d970ddcf9910d0bc16e7fd134383ac51172248b868ca2df2927b2e7e2e38`  
		Last Modified: Sun, 27 Dec 2026 00:03:43 GMT  
		Size: 7.4 MB (7426581 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f2a9e27416536debb73fde299b0b51c5d0f2c5cb265ff83104f471a4c3ff174`  
		Last Modified: Sun, 27 Dec 2026 00:03:43 GMT  
		Size: 15.7 KB (15719 bytes)  
		MIME: application/vnd.in-toto+json
