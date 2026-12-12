## `jetty:12-jdk17-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:65f6e48d17a19f8b21506ec90b1603df3fc1840d85cb5c2c466162a705c3f765
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk17-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:092c4c31de96a97ed19c0d1ed77912be96d3650692fa8bf481bff0a474d14401
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.6 MB (290631958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e4c464a3c7693f32070bb880035ac6e3761be4ea992b98c8d44d84456d43524`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:44 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:44 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:09:44 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:09:44 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:44 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sat, 12 Dec 2026 00:20:10 GMT
ENV JETTY_VERSION=12.1.16
# Sat, 12 Dec 2026 00:20:10 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sat, 12 Dec 2026 00:20:10 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sat, 12 Dec 2026 00:20:10 GMT
ENV TMPDIR=/tmp/jetty
# Sat, 12 Dec 2026 00:20:10 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:20:10 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sat, 12 Dec 2026 00:20:10 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sat, 12 Dec 2026 00:20:10 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sat, 12 Dec 2026 00:20:10 GMT
WORKDIR /var/lib/jetty
# Sat, 12 Dec 2026 00:20:10 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sat, 12 Dec 2026 00:20:10 GMT
USER jetty
# Sat, 12 Dec 2026 00:20:10 GMT
EXPOSE map[8080/tcp:{}]
# Sat, 12 Dec 2026 00:20:10 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 12 Dec 2026 00:20:10 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df1cc985549ff5e7a76f8c10760d2536c423a2cde091612c892ed3b18d6a3a99`  
		Last Modified: Sat, 12 Dec 2026 00:10:06 GMT  
		Size: 157.4 MB (157429002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff6960bcded12ae5011598f8ebd0d9ed68b2471e3451cf0ea217833c70136bc`  
		Last Modified: Sat, 12 Dec 2026 00:20:29 GMT  
		Size: 78.6 MB (78577189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0fa80ddc03f71e95d259aaadc8d29176104702fd5b471e9136c78a63dd10863`  
		Last Modified: Sat, 12 Dec 2026 00:20:27 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk17-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:4d526a31770142d67baf3153067de729a5483a515022700e2435b4c3faf3d918
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8710905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3b1219ce8a5ffda4902aad957f5a726bb217bf778b9c72f8ed7666e60f6514e`

```dockerfile
```

-	Layers:
	-	`sha256:9c7874ad6002e07765a36a870e1033679f97fee5706d0a21ea83b50a3319510f`  
		Last Modified: Sat, 12 Dec 2026 00:20:28 GMT  
		Size: 8.7 MB (8692204 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5becfa6d56ec1a67928377563c406b258073e19b263d3e2ffaaedfe8ed4e0a21`  
		Last Modified: Sat, 12 Dec 2026 00:20:27 GMT  
		Size: 18.7 KB (18701 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk17-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:4cecbcb880e536684710d04759f619a5d162ec431a6945b8d5ea0880375ba7a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.3 MB (288292115 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3762110ba3fa8c1d627403921e4ac134c382d3deef289bced87ec3a5d68c5aef`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:35 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:35 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:35 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:35 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:35 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sat, 12 Dec 2026 00:21:22 GMT
ENV JETTY_VERSION=12.1.16
# Sat, 12 Dec 2026 00:21:22 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sat, 12 Dec 2026 00:21:22 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sat, 12 Dec 2026 00:21:22 GMT
ENV TMPDIR=/tmp/jetty
# Sat, 12 Dec 2026 00:21:22 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:21:22 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sat, 12 Dec 2026 00:21:22 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sat, 12 Dec 2026 00:21:22 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sat, 12 Dec 2026 00:21:22 GMT
WORKDIR /var/lib/jetty
# Sat, 12 Dec 2026 00:21:22 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sat, 12 Dec 2026 00:21:22 GMT
USER jetty
# Sat, 12 Dec 2026 00:21:22 GMT
EXPOSE map[8080/tcp:{}]
# Sat, 12 Dec 2026 00:21:22 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 12 Dec 2026 00:21:22 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f173f0db59c2dad8f1f47bdbcb6171e8f58cf634f9c04e93a57ec956f0c35fb`  
		Last Modified: Sat, 12 Dec 2026 00:10:56 GMT  
		Size: 156.3 MB (156292818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52d121d6a407df92affdf2bf4633086a9cf917eded0dc7a622f4c70e5eac4074`  
		Last Modified: Sat, 12 Dec 2026 00:21:44 GMT  
		Size: 78.5 MB (78509627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce683786e5c8ec2670a24bc9b08325fec5a00d3dd76949d598b05e0b2c40f331`  
		Last Modified: Sat, 12 Dec 2026 00:21:42 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk17-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:4e29dcf4dcc71fe5c99d1dbab3de6a11ebcc468e6e433a595484343c84fe6386
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8710000 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7191a4c994d76b627e0fde14e364012cb3a5ef973c150291c406045726255ffe`

```dockerfile
```

-	Layers:
	-	`sha256:5e0d81c9dab28d93b9df571d5d02fda91eafbe9ac6ae5e4210f4ca8af597d9a0`  
		Last Modified: Sat, 12 Dec 2026 00:21:42 GMT  
		Size: 8.7 MB (8691171 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:857e9338f24a501f57f083b19764d0876d4d88cd97030ffe27bc469d7db948ef`  
		Last Modified: Sat, 12 Dec 2026 00:21:41 GMT  
		Size: 18.8 KB (18829 bytes)  
		MIME: application/vnd.in-toto+json
