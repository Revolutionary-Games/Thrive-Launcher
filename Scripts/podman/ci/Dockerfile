FROM fedora:45

RUN dnf install -y --setopt=deltarpm=false git git-lfs dotnet-sdk-11.0 p7zip ImageMagick && dnf clean all
RUN git lfs install
