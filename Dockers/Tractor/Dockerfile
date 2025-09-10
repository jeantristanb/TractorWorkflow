# Start with Ubuntu base
FROM ubuntu:22.04

LABEL maintainer="you@example.com" \
      description="Docker image for py3_tractor without Conda, pinned versions"

# Avoid interactive prompts
ENV DEBIAN_FRONTEND=noninteractive

# Update and install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc g++ gfortran make \
    curl wget ca-certificates \
    libbz2-dev libz-dev liblzma-dev \
    libssl-dev libffi-dev \
    libpng-dev libjpeg-dev libtiff-dev libwebp-dev \
    libxml2-dev libcurl4-openssl-dev \
    libx11-dev libxt-dev libxrender-dev libxext-dev libsm-dev libice-dev \
    libpango1.0-dev libcairo2-dev \
    tk-dev \
    fonts-dejavu fonts-inconsolata fonts-ubuntu fonts-freefont-ttf \
    git pkg-config \
    && rm -rf /var/lib/apt/lists/*

# Install Python 3.9 + pip
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 python3-dev python3-pip \
    && ln -s /usr/bin/python3 /usr/bin/python \
    && python -m pip install --upgrade pip wheel setuptools


# Install Python packages with strict versions
RUN pip install \
    numpy==1.26.0 \
    pandas==2.1.1 \
    python-dateutil==2.8.2 \
    pytz==2023.3.post1 \
    tzdata==2023.3 \
    six==1.16.0

# Install R base
RUN apt-get update && apt-get install -y --no-install-recommends \
    r-base \
    && rm -rf /var/lib/apt/lists/*

# Install remotes for versioned R packages
RUN R -e "install.packages('remotes', repos='https://cloud.r-project.org')"

# Install R packages with strict versions (from your YAML)
RUN R -e "remotes::install_version('cli', version='3.6.1', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('codetools', version='0.2-20', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('crayon', version='1.5.3', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('data.table', version='1.14.8', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('doParallel', version='1.0.17', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('dplyr', version='1.1.4', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('ellipsis', version='0.3.2', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('fansi', version='1.0.6', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('foreach', version='1.5.2', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('generics', version='0.1.3', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('getopt', version='1.20.4', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('glue', version='1.6.2', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('iterators', version='1.0.14', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('lifecycle', version='1.0.4', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('magrittr', version='2.0.3', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('optparse', version='1.7.5', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('pillar', version='1.10.1', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('pkgconfig', version='2.0.3', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('R.methodsS3', version='1.8.2', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('R.oo', version='1.27.0', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('R.utils', version='2.13.0', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('R6', version='2.6.1', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('rlang', version='1.1.1', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('tibble', version='3.2.1', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('tidyselect', version='1.2.1', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('utf8', version='1.2.4', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('vctrs', version='0.6.5', repos='https://cloud.r-project.org')" \
 && R -e "remotes::install_version('withr', version='3.0.2', repos='https://cloud.r-project.org')"

RUN git clone https://github.com/Atkinson-Lab/Tractor.git
RUN mkdir -p /bin/ && cp Tractor/scripts/* /bin/ && chmod +x /bin/
# Set working directory
WORKDIR /workdir/

CMD ["/bin/bash"]

