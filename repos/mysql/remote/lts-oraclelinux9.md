## `mysql:lts-oraclelinux9`

```console
$ docker pull mysql@sha256:5f4a2cb7e07ec00c119d129fea05b4f6013017ff1967eec9754c33dbb076be96
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:099b0e1f9fd1b5784a55f36721c5d27ffd25e1f08112e44a66b28470d25142a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263007670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcf78db8f5236fc7e8d89b631c17906ce684cb3174076f1d404e6fb348b98c03`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:33 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:35 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:13 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:14 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:14 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:58 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:50 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:50 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:50 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdb8ea0d22c5521c20a76725a0ee84aff2ac89fd1116fda7efe640fd632b7f0`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1062f937dae4704fc1e1de3833304bfb83c98ad4d5790dedc47a0d0b80bf0353`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 783.6 KB (783558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc3d15f90899b12bc665f72263529bb1a2720473e875e48aec5ad27b2deceadc`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 6.2 MB (6184983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d53386c3c57520970c1670ab0a48bcb9bca876aae85facbf7d8745cabf52e1`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78b364fe600367a89b58ea32889e88f48ed20452584d4de2540d79db5a607b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2f4d262a6c7a13499a67e1f27661da27da89585672de44a9f94e4f2bd27e06`  
		Last Modified: Tue, 22 Dec 2026 02:13:26 GMT  
		Size: 57.2 MB (57155869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db75c86df22fca3eaa3c572b49cc7a9364e8fec94c89bf4f49d3aeae2506fbf`  
		Last Modified: Tue, 22 Dec 2026 02:13:24 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39376ebb05b41e7d60b451611906bc275c01a19564a1915e6ee6cb156b225708`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 158.9 MB (158915480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd2397e4f5f7b7d3d4b88c433aac9845edf11c759d990c9a7fa2553c01f08d9`  
		Last Modified: Tue, 22 Dec 2026 02:13:25 GMT  
		Size: 5.2 KB (5225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:3f9ecaf6410b11fe4f81f5d949afd58ac0ed9c2fe3308b3ad9cfd0065eae587c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16866708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6787baeebe33f2b4784f18ea7226a1a8c642b43d31b0fa83f8d937f42b01c71`

```dockerfile
```

-	Layers:
	-	`sha256:c3566724abcd32a4faaff29dbc4b360e244d2546cbccff4de280a7b6e772dfb5`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 16.8 MB (16831554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37bf935069e0ecc28555bcf03ef4d4fdccfe0f5f549f38a038899d85d7ed8679`  
		Last Modified: Tue, 22 Dec 2026 02:13:22 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:dee632796b42b6162c425ad525c62fd83fe9b0d36e8ebccbaff23391a759e3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259403571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b098e998b6b8a345f3649f90d01fc7d9207bd01c4fbba02afdd58e8e5dca215`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:10:18 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Tue, 22 Dec 2026 02:10:20 GMT
ENV GOSU_VERSION=1.19
# Tue, 22 Dec 2026 02:10:20 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 02:11:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_MAJOR=9.7
# Tue, 22 Dec 2026 02:11:05 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Tue, 22 Dec 2026 02:11:05 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Tue, 22 Dec 2026 02:11:55 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Tue, 22 Dec 2026 02:12:52 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 02:12:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 02:12:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 02:12:52 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Tue, 22 Dec 2026 02:12:52 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46792974cb946ad612b1144eac452188e6ee5d0b98eda523252ba9dc123b9dc9`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fb3c3d41fec04edf6d8ab1ff702142ed5d786e50767ecdee102824c062d6f3`  
		Last Modified: Tue, 22 Dec 2026 02:13:23 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d217ffcbe7c4a4d83dff1eb5eb4421795d475687d78b441457e72963c809f27`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 5.8 MB (5804283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa84737defc6a6f8d960672c39dbb3f2fd4fd258ac3eab3ef90a8731cf9dfc7`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 2.6 KB (2605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d93062c6f397d9957bd85b63451bbec169688af49191034cd89b7c3bd977b5`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74551e4cce106dc4f56bcbc5611875931c098fc382cca5ce5272b153d394c0a8`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 57.2 MB (57171184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f65fcd6eceb5d8c06b92248b87c32d37aa1cc6d83265ce43acba1546304398`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c1be4a3832c6882532894eb01f81f36bdc8659422712f3594a7142226ff8e8`  
		Last Modified: Tue, 22 Dec 2026 02:13:31 GMT  
		Size: 157.2 MB (157180420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9cc86911521733965a76018ff44c67be1c4713a3e740d19f65deda96e2c97b7`  
		Last Modified: Tue, 22 Dec 2026 02:13:29 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:c40536fd3c882d7a1c8638b62b9eff40bc41f75b36bf42c09af1d8bb5df93f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16865521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ffb3214a2151d9ec6688e7ff3607c0e53be997428b74b6a2131924e96d3367`

```dockerfile
```

-	Layers:
	-	`sha256:2166c975bebbca77053dcc70caae01a0afba53b0e5dcce5b93ae3bfc3359ec41`  
		Last Modified: Tue, 22 Dec 2026 02:13:28 GMT  
		Size: 16.8 MB (16830026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71bcfa5bbbee2e4171e98dcb0a9d9a8b38336421ac6932b20e16fc952c86d0a0`  
		Last Modified: Tue, 22 Dec 2026 02:13:27 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json
