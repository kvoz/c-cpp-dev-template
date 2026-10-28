FROM debian:trixie

ARG USERNAME=dev
ARG USER_UID=1000
ARG USER_GID=1000

ENV LANG=C.UTF-8

# x86 GCC toolchain (incl. -m32), LLVM toolchain with sanitizer runtime and libc++,
# build systems, dependency fetching, analysis, coverage, docs and debug tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential gcc-multilib g++-multilib \
    cmake ninja-build meson pkg-config autoconf automake libtool libtool-bin ccache bear \
    clang clangd clang-tidy clang-format lldb llvm libclang-rt-dev libc++-dev libc++abi-dev \
    cppcheck valgrind gdb strace gcovr lcov doxygen graphviz \
    git openssh-client ca-certificates curl wget zip unzip file less sudo \
    usbutils pipx \
    && rm -rf /var/lib/apt/lists/*

# Non-root user with access to serial ports (dialout) and USB devices (plugdev)
RUN groupadd -g ${USER_GID} ${USERNAME} \
    && useradd -m -s /bin/bash -u ${USER_UID} -g ${USER_GID} -G dialout,plugdev ${USERNAME} \
    && echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/${USERNAME} \
    && chmod 0440 /etc/sudoers.d/${USERNAME}

USER ${USERNAME}

# cmake-format is not packaged in Debian
RUN pipx install cmakelang
ENV PATH="/home/${USERNAME}/.local/bin:${PATH}"
