# Maintainer: Markus Pesch <markus.pesch plus apps at cryptic.systems>

pkgbase=artifacthub
pkgname=(
  'artifacthub-cli'
  'artifacthub-hub'
  'artifacthub-scanner'
  'artifacthub-tracker'
)
pkgver=1.25.0 # renovate: datasource=github-tags depName=artifacthub/hub extractVersion='^v?(?<version>.*)$'
pkgrel=1
pkgdesc="Find, install and publish Cloud Native packages"
arch=('aarch64' 'x86_64')
url="https://github.com/artifacthub/hub"
license=('Apache 2.0')
makedepends=("go" "tensorflow")
source=(
  "$url/archive/refs/tags/v${pkgver}.zip"
)
sha512sums=('8e11620e84fc56800af0d119f0eb7eadf18903385a162bdf1ea8751ba7dc0d89c70cb5862fcd8b0fb6636b74bf016f39c93a6c7efdaa8344dbe02fd2f3a13c3f')
b2sums=('43808d4f271c2c7ad06b89376cf6de862fe04b800efa6b405fdc6b249ac84edc79aaf4fc8a350d4c39b912c3f7bd91b82f06ef789b06763fd8f6a01a40b11446')

prepare() {
  cd hub-${pkgver}

  export GONOSUMDB="${GONOSUMDB}"
  export GOPATH="${srcdir}"
  export GOPROXY="${GOPROXY}"

  env | sort | grep -E '^C?GO'

  go mod download -modcacherw
}

build() {
  # https://wiki.archlinux.org/title/Go_package_guidelines
  export CGO_CPPFLAGS="${CPPFLAGS}"
  export CGO_CFLAGS="${CFLAGS}"
  export CGO_CXXFLAGS="${CXXFLAGS}"
  export CGO_LDFLAGS="${LDFLAGS}"

  export GONOSUMDB="${GONOSUMDB}"
  export GOPATH="${srcdir}"
  export GOPROXY="${GOPROXY}"

  env | sort | grep -E '^C?GO'

  for bin in ah scanner; do
    echo "building ${bin}..."

    cd "hub-${pkgver}/cmd/${bin}"

    go build -v \
      -buildmode=pie \
      -mod=readonly \
      -modcacherw \
      -ldflags "\
        -linkmode external
        -X main.version=${pkgver}
        -X main.gitCommit=${pkgver}
      " \
      -trimpath \
      -o "${bin}" .

    cd "${srcdir}"
  done
}

package_artifacthub-cli() {
  pkgdesc="Artifact Hub CLI tool"

  # binary
  install -D --mode 0755 "hub-${pkgver}/cmd/ah/ah" "$pkgdir/usr/bin/ah"

  # license
  install -D --mode 0755 "hub-${pkgver}/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}

package_artifacthub-hub(){
  pkgdesc="Artifact Hub is a web-based application that enables finding, installing, and publishing Kubernetes packages"

  install -D --mode 0755 "hub-${pkgver}/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}

package_artifacthub-scanner(){
  pkgdesc="Artifact Hub scanner tool"
  depends=(
    "artifacthub-hub"
  )

  install -D --mode 0755 "hub-${pkgver}/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}

package_artifacthub-tracker(){
  pkgdesc="Artifact Hub tracker tool"
  depends=(
    "artifacthub-hub"
  )

  install -D --mode 0755 "hub-${pkgver}/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
