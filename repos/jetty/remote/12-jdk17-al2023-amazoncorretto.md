## `jetty:12-jdk17-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:e5e86b9f8cf773c19a7a4510eccb1deb6d79c0236b4b07d35ed4208b641947d6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk17-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:7e65af2c3de50ce8a12c26c64d7db1608a8711840f034b56592b0455237126f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.7 MB (290660235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73b647b4fee14067b2a246fb2e1a8c0a7fc539cda70aff49c059136300bfd972`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:33 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:33 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:33 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:33 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:33 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 17 Dec 2026 22:35:24 GMT
ENV JETTY_VERSION=12.1.16
# Thu, 17 Dec 2026 22:35:24 GMT
ENV JETTY_HOME=/usr/local/jetty
# Thu, 17 Dec 2026 22:35:24 GMT
ENV JETTY_BASE=/var/lib/jetty
# Thu, 17 Dec 2026 22:35:24 GMT
ENV TMPDIR=/tmp/jetty
# Thu, 17 Dec 2026 22:35:24 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 22:35:24 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Thu, 17 Dec 2026 22:35:24 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Thu, 17 Dec 2026 22:35:24 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Thu, 17 Dec 2026 22:35:24 GMT
WORKDIR /var/lib/jetty
# Thu, 17 Dec 2026 22:35:24 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Thu, 17 Dec 2026 22:35:24 GMT
USER jetty
# Thu, 17 Dec 2026 22:35:24 GMT
EXPOSE map[8080/tcp:{}]
# Thu, 17 Dec 2026 22:35:24 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Thu, 17 Dec 2026 22:35:24 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed27fbbad9e79284561195f9d13912b719c35788be6dc7215f0b9bf8a676131`  
		Last Modified: Thu, 17 Dec 2026 22:12:16 GMT  
		Size: 157.4 MB (157430146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6088b4e193f1a18b537bfa2c93469409696169680de0a7b851761f9d4eee0e25`  
		Last Modified: Thu, 17 Dec 2026 22:36:03 GMT  
		Size: 78.6 MB (78580029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d8dfe4cf407ef017f8e87b85110592c2afdcc077210759d8e7f017ebd15ed9a`  
		Last Modified: Thu, 17 Dec 2026 22:36:01 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk17-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:4f096b13c8882005f4e5071a0561b7ca9930bf0853ba6e3ed8022be0c8d61377
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8922507 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2cf52545a9218f22a2c43f303b89e3bceab7afdaa0fb1be953337473043f1f2d`

```dockerfile
```

-	Layers:
	-	`sha256:7c8b4effbbc9b75c20687122698072a779bdd113739ee4614f16860d1c557f83`  
		Last Modified: Thu, 17 Dec 2026 22:36:02 GMT  
		Size: 8.9 MB (8903806 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:015a9a8c68b44f26c4964ba2def84c5e3a0c76b3e661a08430700873adb99eaa`  
		Last Modified: Thu, 17 Dec 2026 22:36:01 GMT  
		Size: 18.7 KB (18701 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk17-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:9cddba2e5096f7b0a35489b108e5a44ef85cc9769030ec37a7f37de491e70f63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.3 MB (288321390 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a90848ca46195455d75a9714e866a826be9bb43a00f1c5d8b92c6dc36a3d1d0`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:39 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:39 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:39 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:39 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:39 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 17 Dec 2026 22:35:48 GMT
ENV JETTY_VERSION=12.1.16
# Thu, 17 Dec 2026 22:35:48 GMT
ENV JETTY_HOME=/usr/local/jetty
# Thu, 17 Dec 2026 22:35:48 GMT
ENV JETTY_BASE=/var/lib/jetty
# Thu, 17 Dec 2026 22:35:48 GMT
ENV TMPDIR=/tmp/jetty
# Thu, 17 Dec 2026 22:35:48 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 22:35:48 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Thu, 17 Dec 2026 22:35:48 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Thu, 17 Dec 2026 22:35:48 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Thu, 17 Dec 2026 22:35:48 GMT
WORKDIR /var/lib/jetty
# Thu, 17 Dec 2026 22:35:48 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Thu, 17 Dec 2026 22:35:48 GMT
USER jetty
# Thu, 17 Dec 2026 22:35:48 GMT
EXPOSE map[8080/tcp:{}]
# Thu, 17 Dec 2026 22:35:48 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Thu, 17 Dec 2026 22:35:48 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11c8c0fbd782ba75f77c9cfc8a234c50763d218ea8390a1f7bb23700a1e9429d`  
		Last Modified: Thu, 17 Dec 2026 22:12:24 GMT  
		Size: 156.3 MB (156292810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7008d3a3fa502c3b48776ae3e0f7b6ac95952d30ba46906b93b3790474a1d98`  
		Last Modified: Thu, 17 Dec 2026 22:36:35 GMT  
		Size: 78.5 MB (78515531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:545b6ce15dee347461798fbcbc90a79eac7828df31e9e237526eb26204fc2f47`  
		Last Modified: Thu, 17 Dec 2026 22:36:33 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk17-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:4fdc603c6d4e2302fbac2cfabff3e0be15f02422841631279ce333c8a9dd68f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8921602 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:397e7147586d5f577c3e76e68c6c62b5bb0337d387cd2c85a422b578a5b94593`

```dockerfile
```

-	Layers:
	-	`sha256:8318433609a0a3d5bef73da7f510b5900fd0166e84caf9828e712dc77c109579`  
		Last Modified: Thu, 17 Dec 2026 22:36:33 GMT  
		Size: 8.9 MB (8902773 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1bbceec3a98248f56d21b48a75ffc692d90b6e7db0424da26af46d400b1623d`  
		Last Modified: Thu, 17 Dec 2026 22:36:33 GMT  
		Size: 18.8 KB (18829 bytes)  
		MIME: application/vnd.in-toto+json
