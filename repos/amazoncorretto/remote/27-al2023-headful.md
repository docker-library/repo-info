## `amazoncorretto:27-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:6712a9555582e6414185a7aebb19a18007f88d769178a4421f02d7d3ab797ef3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:bab8b37d6da38e1ec50a02b96631d51d19486f0d71e0d5fe3e1810e31a42c459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.5 MB (160528780 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86e56483d39e794d54a7b911a649cde7b16aae1e147246a98c1c6e2916cec815`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:01 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:12:01 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:12:01 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:12:01 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:12:01 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:12:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c41e13fddf82c294ca885a758696b220cd37efc40945992881c354dde6911055`  
		Last Modified: Fri, 04 Dec 2026 03:12:20 GMT  
		Size: 106.0 MB (105962946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:47b28f4bb8cb109fb40f7e164029578a98d3fd587f5efd51b2ca36cc8741b082
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5240268 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc0dcc7f5ed8e7e5255401473ab1a6a31e8933e7a7319373a9afb61abf79c70b`

```dockerfile
```

-	Layers:
	-	`sha256:f767496a6f300c428f864d97dbcd8ca12117e853560d0b788d1e9f7cd416356f`  
		Last Modified: Fri, 04 Dec 2026 03:12:18 GMT  
		Size: 5.2 MB (5230845 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2fc2696cc843c2803ab706279de3aa069b154475ec9bd18aa917074b5140a4e6`  
		Last Modified: Fri, 04 Dec 2026 03:12:18 GMT  
		Size: 9.4 KB (9423 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:241eca621833628790fbcff842fa75735de925d867f397e0ac52e5b60e67903f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158484684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11027ff6b81aa6f2664e2386ee448f8799e2ccc543e7fd6eeaee6a594224b737`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:09 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:12:09 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:12:09 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:12:09 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:12:09 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:12:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f03acb92a2885eff176f21007cad22d8189eb29dfb0efff3e174db350398e6f9`  
		Last Modified: Fri, 04 Dec 2026 03:12:30 GMT  
		Size: 105.0 MB (105035315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:789f0d15e9b45ee47ab9774e241776bfa34f93fa7b4c66980afe20fd9c77d87c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5239172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fbb10e08cf457b4ac1d49bb63b2342c236c8fe0d368d6f9f9baec99b38042be`

```dockerfile
```

-	Layers:
	-	`sha256:1c88e867af39acd53029532ae9a2edd73676948d341ebf682cffe3a2d5ca0344`  
		Last Modified: Fri, 04 Dec 2026 03:12:27 GMT  
		Size: 5.2 MB (5229656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1beb529835584226fbe8f3172346173430ddc84c8455e68e20f8f995dc64360d`  
		Last Modified: Fri, 04 Dec 2026 03:12:27 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
