FROM ubuntu:24.04

EXPOSE 5001

WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y curl xz-utils \
    && arch="$(uname -m)" \
    && case "$arch" in x86_64) node_arch=x64 ;; aarch64) node_arch=arm64 ;; *) echo "unsupported arch: $arch"; exit 1 ;; esac \
    && curl -fsSL "https://nodejs.org/dist/v16.20.2/node-v16.20.2-linux-${node_arch}.tar.xz" | tar -xJ -C /usr/local --strip-components=1 \
    && rm -rf /var/lib/apt/lists/*

COPY . .

RUN npm install && npm run build && npm install -g serve

CMD ["serve", "-s", "-l", "5001", "build"]
