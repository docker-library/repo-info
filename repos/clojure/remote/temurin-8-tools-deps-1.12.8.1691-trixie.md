## `clojure:temurin-8-tools-deps-1.12.8.1691-trixie`

```console
$ docker pull clojure@sha256:3d6acff14375ce6c6197b433c7310458f4b535ef0455c38decccebf9a065b1b6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:ee8972d5f6b93dec47d29f4594e744d07c42edfc660e242024a26ad5d943268c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.9 MB (187881456 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38005282538fcf604e563d770023241629de735cdd5cfd6ca73f2e5d376dd64e`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:09:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:09:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:09:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:09:48 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:09:48 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:10:06 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:10:06 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:10:06 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d916fd80dced40214d3e3c5dff465d5914540f25f5a6579dd530f775eb0e333`  
		Last Modified: Sat, 26 Dec 2026 23:11:08 GMT  
		Size: 55.2 MB (55210255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b53cec18e8067674a2bcbe9ce68eb0685ce1505c72c9db80e5b405ebafa790`  
		Last Modified: Sat, 26 Dec 2026 23:11:09 GMT  
		Size: 83.2 MB (83166564 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b224322efe1fcec7a8ba48a121c1c4f225a2460fd8941f7af4a75d6ea46cb3f`  
		Last Modified: Sat, 26 Dec 2026 23:11:06 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:68ba43671fd45e020200aac3a79f418f14691b58239adbac2f29186a5d84062d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7662845 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e36e9686eca9d2cfdc166ccc21cc167efa07d2d4490f591556d0102ef0768767`

```dockerfile
```

-	Layers:
	-	`sha256:0443231d298db15a16c29d4da18df56ea56d4a3ae082e729e54410436a1d8d74`  
		Last Modified: Sat, 26 Dec 2026 23:11:06 GMT  
		Size: 7.6 MB (7648521 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f526f9d1508b6a25ea2a02f479f2be582ea74ef90a99a28c6494839e61f1b91`  
		Last Modified: Sat, 26 Dec 2026 23:11:06 GMT  
		Size: 14.3 KB (14324 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:db3c41dfdff022b93026727a49a441246cdd61a131ac4ae627f86dab0e54a87e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.2 MB (187174567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7197ab7eec8b4822e132778229402b529f509aafb80725dd93e147e487197b10`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:15:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:15:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:15:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:15:25 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:15:25 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:15:44 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:15:44 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:15:44 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ee064aeb83ee1370f1988694372bf3edc9dbf4e6bd22c91299dbdcf7c9a77bd`  
		Last Modified: Sat, 26 Dec 2026 23:16:32 GMT  
		Size: 54.3 MB (54306538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4adbb4db776e5bc2fd7059d434ba6c2214ab2a96ee83bda9c27b9d60f55ad995`  
		Last Modified: Sat, 26 Dec 2026 23:16:32 GMT  
		Size: 83.0 MB (82999323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ef4921ef7d073ec61c30e54416aba958ee1ab971e8a9959c92ab6624192c8e1`  
		Last Modified: Sat, 26 Dec 2026 23:16:30 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:00691f59f9574fea9cafadc72c0fe4d54ef054e43dbf8b3bcad80b9f88b5cb02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7670083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d26ca3f938be5cec25964480601796619619a23267fbe174433999a58226cfa8`

```dockerfile
```

-	Layers:
	-	`sha256:626f4c132143b6ba64d29dcb8d9603b4af87c2334182e2066a32568046a4ef48`  
		Last Modified: Sat, 26 Dec 2026 23:16:30 GMT  
		Size: 7.7 MB (7655642 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2441ce7fd91dd152a59a08a0a96550fa8aa6544c096e4f91307334def1b4b4d`  
		Last Modified: Sat, 26 Dec 2026 23:16:30 GMT  
		Size: 14.4 KB (14441 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:c439fe3eabc28b63149b473d954179eebb334c5d7b3bddbdb85f2a5ae3fa29fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.6 MB (194599427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e0cd035d17b0df05bdf48773ee45e89623fd45f3c3029556dab647baa153305`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:00:40 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:00:40 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:00:40 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:00:40 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:00:41 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:44:37 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:44:38 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:44:38 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01a265fa08d8ddec895e231838f2b5841a03093ad95bbd6871bec6c2f379effc`  
		Last Modified: Sat, 19 Dec 2026 10:03:26 GMT  
		Size: 52.7 MB (52706498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf121bd9d0a9c36c69576abc955b54df7826a922d2203f440a069956740324ad`  
		Last Modified: Sat, 26 Dec 2026 23:46:07 GMT  
		Size: 88.6 MB (88579287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d859d0157303e4810571a88e583bc2ba932555f7d20b063df99c59dc1aa5dafa`  
		Last Modified: Sat, 26 Dec 2026 23:46:05 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:9761f661ad65962679339a6fc346c443e88cdf52feab5f0c3e820b81e3456bcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7666823 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c07822e74d77e37eebe15f05fa7567f866e9bc55f444aad784c7128d017fe93`

```dockerfile
```

-	Layers:
	-	`sha256:cf0394d3d4f206e55e23a64a9e0899f378cbd6cfb5462b798aefb2588a1db236`  
		Last Modified: Sat, 26 Dec 2026 23:46:05 GMT  
		Size: 7.7 MB (7653405 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5259ea7c8fb9dc9f831a0e1853e9e530ebca45b5da9a979f802fc074fe318d49`  
		Last Modified: Sat, 26 Dec 2026 23:46:05 GMT  
		Size: 13.4 KB (13418 bytes)  
		MIME: application/vnd.in-toto+json
