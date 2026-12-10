# The Ubuntu release of the base image. The R .deb, the Microsoft repo, the
# r-universe and the plnr snapshot follow it; apt package names and the Python
# version below do not. CRAN_CHECKPOINT_BINARY comes from the workflow on main
# and names the release in its path; the check below stops the build when it
# names another one.
ARG UBUNTU_CODENAME=noble
FROM docker.io/ubuntu:${UBUNTU_CODENAME}

ARG UBUNTU_CODENAME
ARG R_VERSION=4.6.1
ARG CRAN_CHECKPOINT_BINARY=https://packagemanager.posit.co/cran/__linux__/noble/2026-12-09
ARG CRAN_CHECKPOINT_SOURCE=https://packagemanager.posit.co/cran/2026-12-09

ARG AIRFLOW_UID=50000
ARG AIRFLOW_GID=50000

ARG GITHUB_PAT=X

LABEL org.opencontainers.image.authors="Richard Aubrey White <hello@rwhite.no>"
LABEL org.opencontainers.image.source=https://github.com/niphr/cs
LABEL org.opencontainers.image.description="R base image with version $R_VERSION for CS9"
LABEL org.opencontainers.image.licenses=MIT


ENV R_HOME="/opt/R/${R_VERSION}/lib/R"
ENV DEBIAN_FRONTEND=noninteractive

# Posit Package Manager serves a binary for whatever release the URL names, and
# R installs it without complaint. A jammy URL on noble ships jammy binaries.
RUN case "$CRAN_CHECKPOINT_BINARY" in \
      */__linux__/${UBUNTU_CODENAME}/*) ;; \
      *) echo "CRAN_CHECKPOINT_BINARY=$CRAN_CHECKPOINT_BINARY does not name __linux__/${UBUNTU_CODENAME}" >&2; exit 1 ;; \
    esac

# Make apt resilient to transient network failures
RUN echo 'Acquire::Retries "5";' > /etc/apt/apt.conf.d/80-retries

# The noble base image ships a user 'ubuntu' with uid 1000. Images built on this
# one create their own uid-1000 user (ruser in the SSH workspace).
RUN if id ubuntu >/dev/null 2>&1; then userdel -r ubuntu; fi

########################
# Locale configuration #
########################

ENV TZ="Europe/Oslo"
RUN echo TZ="Europe/Oslo" >> /etc/profile

RUN apt-get update -y && \
    apt-get install -y \
    locales && \
    apt-get clean all

ENV LANGUAGE=en_US:en
ENV LANG=en_US.UTF-8
ENV LC_ALL=en_US.UTF-8
RUN locale-gen en_US.UTF-8

##############################
# Libraries and applications #
##############################

RUN apt-get update -y && \
    apt-get install -y \
    apt-transport-https \
    autofs \
    bubblewrap \
    ca-certificates \
    cargo \
    cifs-utils \
    cron \
    curl \
    default-jdk \
    default-jre \
    dvipng \
    fontconfig \
    freeglut3-dev \
    ftp \
    gdebi-core \
    gfortran \
    gfortran-11 \
    gh \
    git \
    gnupg \
    jags \
    jq \
    krb5-user \
    libclang-dev \
    libcurl4-openssl-dev \
    libfribidi-dev \
    libgeos-c1t64 \
    libgdal-dev \
    libgfortran-11-dev \
    libgit2-dev \
    libglpk-dev \
    libglu1-mesa-dev \
    libgsl-dev \
    libharfbuzz-dev \
    libicu74 \
    libjq-dev \
    libmagick++-dev \
    libnetcdf-dev \
    libomp-dev \
    libopenblas-dev \
    libopenblas-pthread-dev \
    libopenblas0 \
    libopenblas0-pthread \
    libpoppler-cpp-dev \
    libproj-dev \
    libprotobuf-dev \
    libsodium-dev \
    libssl-dev \
    libudunits2-dev \
    mesa-common-dev \
    ncftp \
    netcdf-bin \
    openssh-server \
    pandoc \
    perl \
    protobuf-compiler \
    psmisc \
    python3 \
    python3-pip \
    qpdf \
    rrdtool \
    rsync \
    rsyslog \
    software-properties-common \
    sssd-krb5 \
    sshpass \
    sudo \
    supervisor \
    tex-common \
    texinfo \
    tini \
    tk \
    tk-dev \
    tmux \
    tzdata \
    unzip \
    vim \
    wget \
    zip \
    zsh && \
    apt-get clean all && \
    rm -rf /var/lib/apt/lists/*

RUN ln -s /usr/bin/python3 /usr/bin/python

RUN curl -L -o /usr/local/bin/wait-for-it.sh https://raw.githubusercontent.com/vishnubob/wait-for-it/master/wait-for-it.sh && \
    chmod +x /usr/local/bin/wait-for-it.sh

# Node.js
RUN mkdir -p /etc/apt/keyrings && \
    curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg && \
    NODE_MAJOR=20 && \
    echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" > /etc/apt/sources.list.d/nodesource.list && \
    apt-get update && \
    apt-get remove -y libnode-dev && \
    apt-get install -y nodejs

# needed temporarily for updated versions of git, but can remove later
# can also remove software-properties-common (above)!
RUN add-apt-repository ppa:git-core/ppa -y && \
    apt-get update -y && \
    apt-get upgrade -y && \
    apt-get clean all && \
    rm -rf /var/lib/apt/lists/*

#############
# Databases #
#############

# Postgresql
RUN apt-get update -y && \
    apt-get install -y \
    odbc-postgresql \
    postgresql
    
# MSSQL drivers
RUN curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg \
  && . /etc/os-release \
  && echo "deb [arch=amd64 signed-by=/usr/share/keyrings/microsoft-prod.gpg] https://packages.microsoft.com/ubuntu/${VERSION_ID}/prod ${VERSION_CODENAME} main" > /etc/apt/sources.list.d/mssql-release.list \
  && apt-get update \
  && ACCEPT_EULA=Y apt-get install --yes --no-install-recommends msodbcsql17

# bcp for copying data directly to MSSQL
RUN ACCEPT_EULA=Y DEBIAN_FRONTEND=noninteractive apt-get install --yes mssql-tools && \
    apt-get clean all && \
    rm -rf /var/lib/apt/lists/* && \
    rm -rf /etc/apt/sources.list.d/mssql-release.list
RUN echo PATH="$PATH:/opt/mssql-tools/bin" >> /etc/profile
RUN echo export PATH >> /etc/profile

# COPY content/odbcinst.ini /tmp/odbcinst.ini
# RUN cat /tmp/odbcinst.ini >> /etc/odbcinst.ini

#####
# R #
#####

# Install R
RUN . /etc/os-release && \
    wget --tries=5 --retry-connrefused --waitretry=10 https://cdn.rstudio.com/r/ubuntu-$(echo $VERSION_ID | tr -d .)/pkgs/r-${R_VERSION}_1_amd64.deb && \
    apt-get update -qq && \
    DEBIAN_FRONTEND=noninteractive apt-get install -f -y ./r-${R_VERSION}_1_amd64.deb && \
    ln -s /opt/R/${R_VERSION}/bin/R /usr/bin/R && \
    ln -s /opt/R/${R_VERSION}/bin/Rscript /usr/bin/Rscript && \
    ln -s /opt/R/${R_VERSION}/lib/R /usr/lib/R && \
    rm r-${R_VERSION}_1_amd64.deb && \
    apt-get clean all && \
    rm -rf /var/lib/apt/lists/*

# fix rJava config
RUN R CMD javareconf

# install2.r
COPY content/install2.r /usr/local/bin/install2.r
RUN chmod +x /usr/local/bin/install2.r

# Rprofile.site - change the repos from default
RUN echo "options(repos = c(CRAN_BINARY = '$CRAN_CHECKPOINT_BINARY',CRAN_SOURCE = '$CRAN_CHECKPOINT_SOURCE'), download.file.method = 'libcurl')" >> $R_HOME/etc/Rprofile.site
# get bcp to work from inside R
RUN echo Sys.setenv\(PATH=\"$PATH:/opt/mssql-tools/bin\"\) >> $R_HOME/etc/Rprofile.site
# Set TZ
RUN echo Sys.setenv\(TZ=\"Europe/Oslo\"\) >> $R_HOME/etc/Rprofile.site

RUN echo "_R_S3_METHOD_REGISTRATION_NOTE_OVERWRITES_=0" >> $R_HOME/etc/Renviron
RUN echo "R_PROGRESSR_ENABLE=TRUE" >> $R_HOME/etc/Renviron

RUN Rscript -e "install.packages(c('littler','docopt'), repos = 'https://cloud.r-project.org')"
RUN ln -s $R_HOME/library/littler/bin/r /usr/local/bin/r

RUN install2.r --error --skipinstalled -d TRUE -n 6 \
    tinytex \
    devtools

##############
# Publishing #
##############

# Install TinyTeX
# The standalone install-bin-unix.sh shell installer was silently exiting 0
# without installing anything. Use the tinytex R package's own installer
# instead — better error handling, maintained alongside the R package, and
# installs into a fixed dir. Verify tlmgr is on PATH afterwards so any silent
# failure surfaces here rather than three commands later.
RUN Rscript -e "tinytex::install_tinytex(dir = '/opt/TinyTeX', force = TRUE)" && \
    /opt/TinyTeX/bin/*/tlmgr option sys_bin /usr/local/bin && \
    /opt/TinyTeX/bin/*/tlmgr path add && \
    command -v tlmgr && \
    apt-get clean all && \
    rm -rf /var/lib/apt/lists/*

# tinytex needed packages
RUN tlmgr repository list
RUN tlmgr repository add https://ctan.uib.no/systems/texlive/tlnet
RUN tlmgr option repository https://ctan.uib.no/systems/texlive/tlnet
RUN tlmgr update --self
RUN tlmgr install \
    algorithms \
    algorithmicx \
    babel-norsk \
    background \
    blindtext \
    charter \
    collection-latexextra \
    datetime \
    ec \
    everypage \
    fancyhdr \
    float \
    fmtcount \
    fontawesome5 \
    fpl \
    hardwrap \
    hyphen-norwegian \
    koma-script \
    ly1 \
    mathdesign \
    mathpazo \
    morefloats \
    multirow \
    palatino \
    pgf \
    setspace \
    siunitx \
    svg \
    textcase \
    titlesec \
    trimspaces \
    tufte-latex \
    units \
    ulem \
    xcolor \
    xifthen

# quarto
RUN curl -LO https://quarto.org/download/latest/quarto-linux-amd64.deb && gdebi --non-interactive quarto-linux-amd64.deb

# Render one PDF as root, with the LaTeX setup of the norsyss.cs9 weekly report.
# Quarto installs each missing TeX package here (luatexbase was missing on
# 2026-10-20). A pod runs as uid 1000 and cannot write /opt/TinyTeX, so there it
# fails instead. The build stops when the PDF does not render.
COPY content/quarto-smoke.qmd /tmp/quarto-smoke/quarto-smoke.qmd
RUN cd /tmp/quarto-smoke && \
    quarto render quarto-smoke.qmd --to pdf && \
    test -s quarto-smoke.pdf && \
    rm -rf /tmp/quarto-smoke

# air (Posit R formatter / linter CLI: https://posit-dev.github.io/air/cli.html)
RUN curl --retry 5 --retry-delay 5 --retry-all-errors -LsSf \
    https://github.com/posit-dev/air/releases/latest/download/air-installer.sh \
    | env AIR_INSTALL_DIR=/usr/local/bin sh

##############
# R packages #
##############

# Matrix
RUN R -e "install.packages('Matrix')"

RUN install2.r --error --skipinstalled -n 4 \
    arm \
    \
    \
    bayestestR \
    bibtex \
    blastula \
    blogdown \
    bookdown \
    brew \
    brms\
    \
    \
    caret \
    ClustOfVar \
    corpcor \
    corrr \
    cowplot \
    cranlogs \
    \
    \
    data.table \
    dbplyr \
    DescTools \
    directlabels \
    distill \
    dlnm \
    dlstats \
    drat \
    drc \
    doFuture \
    doSNOW \
    \
    \
    egg \
    encryptr \
    EnvStats \
    EpiEstim \
    epikit \
    epitrix \
    evaluate \
    \
    \
    fancycut \
    flextable \
    fst \
    forecast \
    foreach \
    Formula \
    fracdiff \
    future \
    future.callr \
    future.apply \
    \
    \
    gdtools \
    GeneNet \
    geojsonio \
    ggdendro \
    ggnewscale \
    ggpubr \
    ggrepel \
    ggsurvfit \
    ggthemes \
    ggvis \
    gh \
    git2r \
    glm2 \
    glmnet \
    glmnetUtils \
    globals \
    gower \
    gmailr \
    GPArotation \
    gt \
    gtsummary \
    \
    \
    HDInterval \
    hexSticker \
    Hmisc \
    htmlTable \
    htmltools \
    httpuv \
    huxtable \
    \
    \
    ineq \
    influenceR \
    ISOweek \
    \
    \
    janitor \
    \
    \
    kableExtra \
    keras \
    knitcitations \
    knitr \
    \
    \
    labeling \
    languageserver \
    learnr \
    lemon \
    listenv \
    lobstr \
    lme4 \
    lmtest \
    lomb \
    \
    \
    magick \
    mapproj \
    Matrix \
    MatrixModels \
    matrixStats \
    mclust \
    mem \
    memoise \
    merTools \
    mice \
    miniCRAN \
    missRanger \
    multcomp \
    munsell \
    mvmeta \
    \
    \
    ncdf4 \
    \
    \
    odbc \
    officer \
    openxlsx \
    org \
    \
    \
    packrat \
    pacman \
    pak \
    pander \
    pbapply \
    pbmcapply \
    pbs \
    pkgdown \
    plumber \
    pinp \
    plnr \
    pool \
    pomp \
    postcards \
    ppcor \
    precommit \
    processx \
    profvis \
    progressr \
    pscl \
    PxWebApiData \
    \
    \
    qs2 \
    quantmod \
    quarto \
    \
    \
    RColorBrewer \
    RcppProgress \
    RcppRoll \
    readtext \
    reticulate \
    rio \
    rjtools \
    rmapshaper \
    RMariaDB \
    rmarkdown \
    rms \
    RMySQL \
    RODBC \
    R.oo \
    roxygen2 \
    RPostgres \
    rsvg \
    rticles \
    R.utils \
    \
    \
    S7 \
    samplingbook \
    scholar \
    selectiveInference \
    shiny \
    shinyBS \
    shinycssloaders \
    shinydashboard \
    skimr \
    sortable \
    splitstackshape \
    staplr \
    styler \
    surveillance \
    survey \
    survminer \
    svglite \
    \
    \
    table1 \
    tableHTML \
    tensorflow \
    testthat \
    tidyverse \
    tidymodels \
    timeDate \
    tseries \
    TTR \
    \
    \
    units \
    urca \
    uuid \
    \
    \
    writexl \
    \
    \
    xgboost \
    xlsx \
    xts \
    XML \
    \
    \
    yaml \
    yesno \
    \
    \
    zip

# install2.r reports a package that failed to build as a WARNING and still exits 0,
# so the layer goes green with the package missing. That is how this image shipped
# without leaflet: leaflet needs terra, terra does not compile against the GDAL
# headers in jammy, and nothing reported it.
#
# Assert that every package named in the install2.r block above is installed.
# Keep this list in step when adding or removing a package there.
RUN R -e "pkgs <- c('ClustOfVar','DescTools','EnvStats','EpiEstim','Formula','GPArotation','GeneNet','HDInterval','Hmisc','ISOweek','Matrix','MatrixModels','PxWebApiData','R.oo','R.utils','RColorBrewer','RMariaDB','RMySQL','RODBC','RPostgres','RcppProgress','RcppRoll','S7','TTR','XML','arm','bayestestR','bibtex','blastula','blogdown','bookdown','brew','caret','corpcor','corrr','cowplot','cranlogs','data.table','dbplyr','directlabels','distill','dlnm','dlstats','doFuture','doSNOW','drat','drc','egg','encryptr','epikit','epitrix','evaluate','fancycut','flextable','foreach','forecast','fracdiff','fst','future','future.apply','future.callr','gdtools','geojsonio','ggdendro','ggnewscale','ggpubr','ggrepel','ggsurvfit','ggthemes','ggvis','gh','git2r','glm2','glmnet','glmnetUtils','globals','gmailr','gower','gt','gtsummary','hexSticker','htmlTable','htmltools','httpuv','huxtable','ineq','influenceR','janitor','kableExtra','keras','knitcitations','knitr','labeling','languageserver','learnr','lemon','listenv','lme4','lmtest','lobstr','lomb','magick','mapproj','matrixStats','mclust','mem','memoise','merTools','mice','miniCRAN','missRanger','multcomp','munsell','mvmeta','ncdf4','odbc','officer','openxlsx','org','packrat','pacman','pak','pander','pbapply','pbmcapply','pbs','pinp','pkgdown','plnr','plumber','pomp','pool','postcards','ppcor','precommit','processx','profvis','progressr','pscl','qs2','quantmod','quarto','readtext','reticulate','rio','rjtools','rmapshaper','rmarkdown','rms','roxygen2','rsvg','rticles','samplingbook','scholar','selectiveInference','shiny','shinyBS','shinycssloaders','shinydashboard','skimr','sortable','splitstackshape','staplr','styler','surveillance','survey','survminer','svglite','table1','tableHTML','tensorflow','testthat','tidymodels','tidyverse','timeDate','tseries','units','urca','uuid','writexl','xgboost','xlsx','xts','yaml','yesno'); miss <- pkgs[!vapply(pkgs, requireNamespace, logical(1), quietly = TRUE)]; if (length(miss)) stop('install2.r did not install: ', paste(miss, collapse = ', ')); cat(length(pkgs), 'requested packages all present\n')"

# rstanarm
RUN R -e "install.packages('rstanarm')"

# INLA was installed here until 2026-08-13. REMOVED, do not reinstate without a
# reason and a pin.
#
# It came from https://inla.r-inla-download.org/R/stable, the one repository in
# this image with no pin of any kind. CRAN is a dated snapshot and the cs*
# packages come from a fixed r-universe path, so a transient upstream problem
# there could not be absorbed by a pin.
#
# On 2026-08-13 the nightly build failed because INLA was never fetched at all.
# install.packages() reports an unreachable repository as a WARNING, so R exited
# 0, the layer went green with nothing installed, and the build died on a later
# chmod complaining about a missing file rather than about INLA. The same commit
# had built four hours earlier.
#
# Nothing used it. Checked across norsyss.cs9, norsyss, cs9, cs9example, csdb,
# cstidy and csalert: zero references, not in any DESCRIPTION, and not in
# loadedNamespaces() after norsyss.cs9 loads.

# The cs* packages come from the niphr r-universe, which serves prebuilt Linux
# binaries for this distribution and R version. Two reasons over install_github:
# the packages need no compilation, and the four without an install_github line
# here were silently pinned to whatever the CRAN checkpoint held. On 2026-08-13
# that was csutil 2023.4.25, csalert 2024.6.24, csmaps 2025.8.21 and csdata
# 2026.7.2, against 2026.8.6 or newer in the universe.
#
# getOption('repos') stays in the list so dependencies still resolve from the
# pinned CRAN checkpoint. The universe copies win on version, not repo order,
# so listing it first is a readability choice and not load bearing.
#
# Derive the path from getRversion(). A hardcoded R version returns HTTP 404
# after an R bump, and the install then falls back to source or fails.
#
# These versions are NOT pinned. The universe serves head of main and keeps
# only the newest build, so it has no equivalent of CRAN_CHECKPOINT_*.
# install.packages() reports a missing package or an unreachable repository as a
# WARNING, so R exits 0 and the layer goes green. Assert afterwards instead:
# every package MUST load, and its installed version MUST equal the version the
# universe offers. That fails the build on an outage, on a partial install, and
# on a silent downgrade to the older CRAN checkpoint copy.
RUN R -e "pkgs <- c('csalert','csdata','csdb','csmaps','csstyle','cstidy','cstime','csutil','cs9','cs9example'); \
    uni <- sprintf('https://niphr.r-universe.dev/bin/linux/${UBUNTU_CODENAME}/%s', getRversion()[,1:2]); \
    want <- available.packages(repos = uni)[pkgs, 'Version']; \
    install.packages(pkgs, repos = c(uni, getOption('repos'))); \
    got <- sapply(pkgs, function(p) tryCatch(as.character(packageVersion(p)), error = function(e) NA_character_)); \
    bad <- pkgs[is.na(got) | got != want]; \
    if (length(bad)) stop('cs* install failed or wrong version: ', paste(sprintf('%s want=%s got=%s', bad, want[bad], got[bad]), collapse='; ')); \
    print(data.frame(package = pkgs, version = unname(got)))"

# plnr came from a newer CRAN snapshot than the checkpoint. Added 2026-10-02.
# Since 2026-12-10 the checkpoint holds plnr 2026.9.23 as well, so this layer
# installs the same version again and only keeps the assertion.
#
# Until 2026-12-10 the build workflow passed in the 2026-08-10 snapshot.
# It held plnr 2025.11.22. In that version Plan$add_analysis_from_list() reads
# names(df), and df silently resolves to the function stats::df. plnr 2026.9.23
# fixes it. A newer checkpoint would change most CRAN packages, so this layer
# replaces plnr alone.
#
# The source is the Posit Package Manager snapshot of 2026-10-01 for this release. It
# serves a prebuilt binary for this R version, from the same host as the
# checkpoint. A dated snapshot keeps the layer reproducible; latest would not.
# dependencies = FALSE keeps every plnr dependency at its checkpoint version.
# On 2026-10-02 the checkpoint held every package in the plnr 2026.9.23 Imports,
# and that field sets no minimum version.
#
# Keep this layer after every layer that can install plnr from the checkpoint.
#
# install.packages() reports a failed download or an unreachable repository as
# a WARNING, so R exits 0 and the layer goes green with the old plnr. Assert
# afterwards instead: plnr MUST be 2026.9.23 or newer, it MUST load, and exactly
# one copy MUST exist across .libPaths(), so no old copy can shadow it.
RUN R -e "install.packages('plnr', repos = 'https://packagemanager.posit.co/cran/__linux__/${UBUNTU_CODENAME}/2026-10-01', dependencies = FALSE); \
    got <- tryCatch(as.character(packageVersion('plnr')), error = function(e) NA_character_); \
    if (is.na(got) || package_version(got) < '2026.9.23') stop('plnr install failed or too old: want >= 2026.9.23, got ', got); \
    n <- sum(dir.exists(file.path(.libPaths(), 'plnr'))); \
    if (n != 1) stop('expected exactly one plnr across .libPaths(), found ', n, ': ', paste(.libPaths(), collapse = ' ')); \
    invisible(loadNamespace('plnr')); \
    cat('plnr', got, 'installed and loads\n')"

RUN R -e "devtools::install_github(\"papadopoulos-lab/swereg\", upgrade=\"never\", auth_token = \"$GITHUB_PAT\")"

####################
# Extra R packages #
####################

# norsyss was installed here until 2026-08-13. It is now RETIRED: everything in
# it moved into norsyss.cs9, which was its only consumer. See the notice at
# https://github.com/niphr/norsyss. Do not reinstate it. Anything needing icpc2,
# reports, tariff, fida_pilot, get_and_process_raw_data() or get_providers_n()
# takes them from norsyss.cs9 instead.
#
# Installing it from GitHub HEAD with no version pin is what let the workspace
# pods sit on norsyss 2024.1.8 for over two years with nothing reporting it.

####################
# CS9 #
####################

# Copy config and startup
COPY content/install_ss_and_run_task.sh /usr/local/bin/install_ss_and_run_task.sh
COPY content/install_ss_and_run_task_k8s.sh /usr/local/bin/install_ss_and_run_task_k8s.sh
RUN chmod +x /usr/local/bin/install_ss_and_run_task.sh
RUN chmod +x /usr/local/bin/install_ss_and_run_task_k8s.sh

# The checkout stays. cs9example itself is installed from the r-universe above.
RUN git clone "https://github.com/niphr/cs9example.git" "/cs9example"

####################
# Python libraries #
####################

# The system Python refuses pip installs (PEP 668). This image installs into it
# on purpose, at build time and in pods, so tasks can still pip install.
# pip cannot replace a package apt installed (no RECORD file), so the installs
# that need a newer one use --ignore-installed, and the copy in /usr/local
# shadows the apt one. --ignore-installed also skips uninstalling an older copy
# in /usr/local, leaving two versions side by side; pre-commit therefore
# resolves against the Airflow constraints too, so Airflow reinstalls the same
# versions.
ENV PIP_BREAK_SYSTEM_PACKAGES=1
ARG AIRFLOW_CONSTRAINTS=https://raw.githubusercontent.com/apache/airflow/constraints-3.1.1/constraints-3.12.txt

# reticulate, python, and marrow mailer
RUN echo "RETICULATE_MINICONDA_ENABLED=FALSE" >> $R_HOME/etc/Renviron
RUN echo "RETICULATE_MINICONDA_PATH='/miniconda'" >> $R_HOME/etc/Renviron
RUN echo "RETICULATE_PYTHON='/usr/bin/python3'" >> $R_HOME/etc/Renviron

# https://github.com/marrow/mailer/issues/87
RUN python3 -m pip install --upgrade git+https://github.com/LexMachinaInc/mailer.git
RUN python3 -m pip install --upgrade git+https://github.com/LexMachinaInc/util.git

# https://github.com/lorenzwalthert/precommit
RUN python3 -m pip install --upgrade --ignore-installed pre-commit --constraint ${AIRFLOW_CONSTRAINTS}

###########################################################################
# Preparing for later installations of Posit Workbench and RStudio Server #
###########################################################################

COPY content/install_posit.sh /usr/local/bin/install_posit.sh
RUN chmod +x /usr/local/bin/install_posit.sh

#####################
# Fixing ssl issues #
#####################

# https://stackoverflow.com/questions/57265913/error-tcp-provider-error-code-0x2746-during-the-sql-setup-in-linux-through-te
# https://askubuntu.com/questions/1233186/ubuntu-20-04-how-to-set-lower-ssl-security-level
# https://askubuntu.com/questions/1423215/ubuntu-22-04-how-to-set-lower-ssl-security-level
RUN sed -i '1 i\openssl_conf = default_conf' /etc/ssl/openssl.cnf
RUN echo "[ default_conf ]" >> /etc/ssl/openssl.cnf && \
    echo "ssl_conf = ssl_sect" >> /etc/ssl/openssl.cnf && \
    echo "[ssl_sect]" >> /etc/ssl/openssl.cnf && \
    echo "system_default = ssl_default_sect" >> /etc/ssl/openssl.cnf && \
    echo "[ssl_default_sect]" >> /etc/ssl/openssl.cnf && \
    echo "MinProtocol = TLSv1.2" >> /etc/ssl/openssl.cnf && \
    echo "CipherString = DEFAULT:@SECLEVEL=0" >> /etc/ssl/openssl.cnf

#####################
# Airflow
#####################

# Create non-root 'airflow' user with UID 50000 and GID 50000
# Required for Kubernetes Pod Security Standards compliance and principle of least privilege
RUN groupadd -r -g ${AIRFLOW_GID} airflow && \
    useradd -r -u ${AIRFLOW_UID} -g ${AIRFLOW_GID} -s /bin/bash -m airflow

### install Airflow for Kubernetes execution (for Airflow 3.0+ compatibility)
### Use official Airflow 3.1.1 constraints for known-good dependency versions
### Must install CNCF provider explicitly (not included in [kubernetes] extra)
RUN pip install --ignore-installed apache-airflow[kubernetes]==3.1.1 \
      apache-airflow-providers-cncf-kubernetes==10.8.2 \
      --constraint ${AIRFLOW_CONSTRAINTS} && \
    find /usr/local/lib/python3.12/dist-packages -type d -exec chmod 755 {} \; && \
    find /usr/local/lib/python3.12/dist-packages -type f -exec chmod 644 {} \;

### Set AIRFLOW_HOME to /tmp/airflow for ephemeral worker pods
### This allows any UID to import airflow without permission issues
ENV AIRFLOW_HOME=/tmp/airflow

# Ensure airflow user owns necessary directories and can write to them
RUN mkdir -p /tmp/airflow && \
    chown -R airflow:airflow /tmp/airflow && \
    chmod -R 750 /tmp/airflow && \
    chown -R airflow:airflow /opt/airflow 2>/dev/null || true && \
    chmod -R 750 /opt/airflow 2>/dev/null || true

# Switch to non-root airflow user for all subsequent operations
USER airflow

CMD ["R"]



